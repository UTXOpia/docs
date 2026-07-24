# Deposit `Stalled` vs terminal `Failed` Status — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Introduce a non-terminal `Stalled` deposit state so retryable sweeper/verifier errors stop masquerading as terminal `failed` in the explorer.

**Architecture:** Add a `Stalled` variant to `DepositStatus`. The processing-cycle error handler routes retryable errors to `Stalled` (when `retry_count < max_retries`) and only to `Failed` when retries are exhausted. The retry loop's pool becomes `Stalled` rows; `Failed` is terminal and no longer auto-retried. The web explorer renders `Stalled` as an amber "Retrying" badge (distinct from red "Failed") with a confirmations / last-checked subtext.

**Tech Stack:** Rust (deposit tracker + rusqlite), Next.js/React + TypeScript (explorer).

**Spec:** `docs/superpowers/specs/2026-06-10-deposit-stalled-vs-failed-status-design.md`

---

## File Structure

- `backend/src/deposit_tracker/types.rs` — `DepositStatus` enum + `DepositRecord` helpers (`mark_stalled`, `can_retry`). Owns the lifecycle vocabulary.
- `backend/src/deposit_tracker/sqlite_db.rs` — persistence queries (`get_active`, `get_failed_for_retry`) + their tests.
- `backend/src/deposit_tracker/service.rs` — cycle error routing + `match record.status` arms.
- `backend/src/event_indexer/routes.rs` — deposit status → API string mapping.
- `web/src/app/explorer/components/shared.tsx` — `StatusDot` variant set.
- `web/src/app/explorer/components/deposits-tab.tsx` — status→badge mapping + subtext.

---

## Task 1: Add `Stalled` variant + record helpers (types.rs)

**Files:**
- Modify: `backend/src/deposit_tracker/types.rs` (enum ~18-38, `Display` ~47-63, `FromStr` ~65-82, `mark_failed` ~282, `can_retry` ~308)
- Test: same file `#[cfg(test)]` module (existing, around line 558)

- [ ] **Step 1: Write the failing tests**

Add to the test module in `backend/src/deposit_tracker/types.rs`:

```rust
    #[test]
    fn test_mark_stalled_is_non_terminal() {
        let mut record = DepositRecord::new("t", "addr", "comm", 1000);
        record.mark_stalled("rpc timeout".to_string());
        assert_eq!(record.status, DepositStatus::Stalled);
        assert_eq!(record.error.as_deref(), Some("rpc timeout"));
        // retry count is NOT bumped by mark_stalled (reset_for_retry owns that)
        assert_eq!(record.retry_count, 0);
    }

    #[test]
    fn test_can_retry_uses_stalled_not_failed() {
        let mut record = DepositRecord::new("t", "addr", "comm", 1000);
        record.mark_stalled("e".to_string());
        assert!(record.can_retry(3), "stalled under max_retries is retryable");

        record.retry_count = 3;
        assert!(!record.can_retry(3), "stalled at max_retries is not retryable");

        record.mark_failed("dead".to_string());
        record.retry_count = 0;
        assert!(!record.can_retry(3), "failed is terminal, never retryable");
    }

    #[test]
    fn test_stalled_status_roundtrip() {
        assert_eq!(DepositStatus::Stalled.to_string(), "stalled");
        assert_eq!("stalled".parse::<DepositStatus>().unwrap(), DepositStatus::Stalled);
    }
```

> Note: if `DepositRecord::new`'s signature differs, mirror the constructor used by the existing `create_test_record`/tests in this file.

- [ ] **Step 2: Run tests to verify they fail**

Run: `cargo test -p zkbtc deposit_tracker::types -- --nocapture`
Expected: FAIL — `no variant named Stalled`, `no method named mark_stalled`.

- [ ] **Step 3: Add the `Stalled` variant**

In the `DepositStatus` enum, add after `Claimed` and before `Failed`:

```rust
    /// zkBTC minted
    Claimed,
    /// Retryable error — not terminal; awaiting automatic retry
    Stalled,
    /// Error occurred
    Failed,
```

In `impl Display`, add before the `Failed` arm:

```rust
            Self::Claimed => "claimed",
            Self::Stalled => "stalled",
            Self::Failed => "failed",
```

In `impl FromStr`, add before the `"failed"` arm:

```rust
            "claimed" => Ok(Self::Claimed),
            "stalled" => Ok(Self::Stalled),
            "failed" => Ok(Self::Failed),
```

- [ ] **Step 4: Add `mark_stalled` and update `can_retry`**

Directly above the existing `mark_failed`:

```rust
    /// Mark as stalled — a retryable error occurred. Non-terminal: the retry
    /// loop will reset this back to a resume status after backoff.
    pub fn mark_stalled(&mut self, error: String) {
        self.error = Some(error);
        self.status = DepositStatus::Stalled;
        self.touch();
    }
```

Change `can_retry` to gate on `Stalled`:

```rust
    /// Check if eligible for retry based on max retries
    pub fn can_retry(&self, max_retries: u32) -> bool {
        self.status == DepositStatus::Stalled && self.retry_count < max_retries
    }
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `cargo test -p zkbtc deposit_tracker::types -- --nocapture`
Expected: PASS (3 new tests). Compiler will also flag non-exhaustive `match` in service.rs — that is fixed in Task 3; this task's tests still compile because they live in types.rs.

> If `cargo test` fails to compile due to the new variant breaking matches elsewhere, that is expected — proceed to Tasks 2-4 which add the missing arms, then re-run the full suite in Task 7. To keep Task 1 green in isolation, run only this module's tests via the path filter above; if the crate won't compile at all, complete Tasks 2-4 first and run this task's assertions in Task 7.

- [ ] **Step 6: Commit**

```bash
git add backend/src/deposit_tracker/types.rs
git commit -m "feat(tracker): add non-terminal Stalled deposit status"
```

---

## Task 2: Route retry pool through `Stalled` (sqlite_db.rs)

**Files:**
- Modify: `backend/src/deposit_tracker/sqlite_db.rs` (`get_active` ~430, `get_failed_for_retry` ~448)
- Test: same file, `test_get_failed_for_retry` ~690

- [ ] **Step 1: Update the failing test to express new semantics**

Replace the body of `test_get_failed_for_retry` so the retry pool is `Stalled`, and `Failed` is excluded:

```rust
    #[test]
    fn test_get_failed_for_retry() {
        let store = SqliteDepositStore::in_memory().unwrap();

        // stalled + under max → retryable
        let mut record1 = create_test_record("test1", "tb1p_1");
        record1.status = DepositStatus::Stalled;
        record1.retry_count = 0;

        // stalled + at max → not retryable
        let mut record2 = create_test_record("test2", "tb1p_2");
        record2.status = DepositStatus::Stalled;
        record2.retry_count = 5;

        // failed is terminal → never in the retry pool
        let mut record3 = create_test_record("test3", "tb1p_3");
        record3.status = DepositStatus::Failed;
        record3.retry_count = 0;

        store.insert(&record1).unwrap();
        store.insert(&record2).unwrap();
        store.insert(&record3).unwrap();

        let retryable = store.get_failed_for_retry(5).unwrap();
        assert_eq!(retryable.len(), 1);
        assert_eq!(retryable[0].id, "test1");
    }
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p zkbtc deposit_tracker::sqlite_db::tests::test_get_failed_for_retry -- --nocapture`
Expected: FAIL — query still selects `status = 'failed'`, returns 0 retryable.

- [ ] **Step 3: Update the queries**

In `get_active`, add `'stalled'` to the parked set (stalled rows are owned by the retry loop, not the active processor):

```rust
            SELECT * FROM deposits
            WHERE status NOT IN ('claimed', 'failed', 'ready', 'stalled')
            ORDER BY created_at ASC
```

In `get_failed_for_retry`, change the status predicate to `'stalled'`:

```rust
            SELECT * FROM deposits
            WHERE status = 'stalled' AND retry_count < ?1
            ORDER BY last_retry_at ASC NULLS FIRST, created_at ASC
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p zkbtc deposit_tracker::sqlite_db::tests::test_get_failed_for_retry -- --nocapture`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add backend/src/deposit_tracker/sqlite_db.rs
git commit -m "feat(tracker): retry pool selects stalled rows; failed is terminal"
```

---

## Task 3: Route cycle errors to `Stalled`/`Failed` + add match arms (service.rs)

**Files:**
- Modify: `backend/src/deposit_tracker/service.rs` (error handler ~1190-1199; `process_deposit` match ~1237; `process_direct_vault_deposit` match ~1277)

- [ ] **Step 1: Add the `Stalled` arms to satisfy match exhaustiveness**

In `process_deposit`, change the terminal-states arm (~1237) to include `Stalled`:

```rust
            DepositStatus::Ready | DepositStatus::Claimed | DepositStatus::Failed | DepositStatus::Stalled => {
                // Terminal/parked states - nothing to do here.
                // Stalled rows are recovered by retry_failed_operations, not this loop.
            }
```

In `process_direct_vault_deposit`, change the matching arm (~1277):

```rust
            DepositStatus::Ready | DepositStatus::Claimed | DepositStatus::Failed | DepositStatus::Stalled => {}
```

- [ ] **Step 2: Route the cycle error by retry budget**

In `process_cycle` (~1190-1199), replace the `mark_failed` call so retryable errors become `Stalled`:

```rust
                // Retryable sweeper/verifier errors → Stalled (auto-retried);
                // only terminal once retries are exhausted (re-fetch for fresh state)
                if !matches!(record.status, DepositStatus::Claimed | DepositStatus::Failed) {
                    if let TrackerError::Sweeper(_) | TrackerError::Verifier(_) = &e {
                        if let Some(mut fresh) = self.db.get_by_address(&address)? {
                            if fresh.retry_count < self.config.max_retries {
                                fresh.mark_stalled(e.to_string());
                            } else {
                                fresh.mark_failed(e.to_string());
                            }
                            self.db.update(&fresh)?;
                            self.publish_update(&fresh).await;
                        }
                    }
                }
```

- [ ] **Step 3: Build to verify exhaustiveness + types**

Run: `cargo build -p zkbtc`
Expected: builds clean (no non-exhaustive `match` errors). If another `match record.status` exists elsewhere, the compiler names it — add `DepositStatus::Stalled` to its parked/terminal arm the same way.

- [ ] **Step 4: Add a routing test**

Append to the `#[cfg(test)]` module in `service.rs` (mirror the construction style of existing service tests; if the service requires heavy setup, place this assertion in `types.rs` instead using `DepositRecord` directly):

```rust
    #[test]
    fn test_error_routing_prefers_stalled_until_exhausted() {
        let max_retries = 3u32;

        let mut under = DepositRecord::new("a", "addr", "comm", 1000);
        under.retry_count = max_retries - 1;
        // simulate the cycle decision
        if under.retry_count < max_retries { under.mark_stalled("e".into()); } else { under.mark_failed("e".into()); }
        assert_eq!(under.status, DepositStatus::Stalled);

        let mut exhausted = DepositRecord::new("b", "addr", "comm", 1000);
        exhausted.retry_count = max_retries;
        if exhausted.retry_count < max_retries { exhausted.mark_stalled("e".into()); } else { exhausted.mark_failed("e".into()); }
        assert_eq!(exhausted.status, DepositStatus::Failed);
    }
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `cargo test -p zkbtc deposit_tracker -- --nocapture`
Expected: PASS (including Task 1 + Task 2 tests now that the crate compiles).

- [ ] **Step 6: Commit**

```bash
git add backend/src/deposit_tracker/service.rs
git commit -m "feat(tracker): route retryable cycle errors to Stalled, Failed only when exhausted"
```

---

## Task 4: Emit `stalled` from the event-indexer API (routes.rs)

**Files:**
- Modify: `backend/src/event_indexer/routes.rs` (status match ~897-905)

- [ ] **Step 1: Add the explicit `Stalled` arm**

In the `let status_str = match dep.status { ... }` block, add before the `_ => "pending"` fallback:

```rust
                    DepositStatus::Verifying => "processing",
                    DepositStatus::Stalled => "stalled",
                    DepositStatus::Failed => "failed",
                    _ => "pending",
```

- [ ] **Step 2: Build to verify**

Run: `cargo build -p zkbtc`
Expected: builds clean.

- [ ] **Step 3: Commit**

```bash
git add backend/src/event_indexer/routes.rs
git commit -m "feat(indexer): expose stalled deposit status in explorer API"
```

---

## Task 5: Add the `stalled` StatusDot variant (web shared.tsx)

**Files:**
- Modify: `web/src/app/explorer/components/shared.tsx` (`StatusDotVariant` ~207, `StatusDot` config ~210-215)

- [ ] **Step 1: Extend the variant union**

```typescript
export type StatusDotVariant = "confirmed" | "processing" | "pending" | "failed" | "stalled";
```

- [ ] **Step 2: Add the `stalled` config (amber, animated — distinct from red failed)**

In the `config` object inside `StatusDot`, add a `stalled` entry:

```typescript
  const config = {
    confirmed: { dot: "bg-green-400", text: "text-green-400", defaultLabel: "Confirmed" },
    processing: { dot: "bg-gray/50 animate-pulse", text: "text-gray-light", defaultLabel: "Processing" },
    pending: { dot: "bg-gray/40", text: "text-gray", defaultLabel: "Pending" },
    stalled: { dot: "bg-amber-400 animate-pulse", text: "text-amber-400", defaultLabel: "Retrying" },
    failed: { dot: "bg-red-400", text: "text-red-400", defaultLabel: "Failed" },
  }[variant];
```

- [ ] **Step 3: Typecheck**

Run: `cd web && bunx tsc --noEmit`
Expected: no new errors.

- [ ] **Step 4: Commit**

```bash
git add web/src/app/explorer/components/shared.tsx
git commit -m "feat(explorer): add stalled (Retrying) status dot variant"
```

---

## Task 6: Map `stalled` + add time-in-state subtext (deposits-tab.tsx)

**Files:**
- Modify: `web/src/app/explorer/components/deposits-tab.tsx` (`getDepositStatusDot` ~35-41; the row render that calls `<StatusDot {...getDepositStatusDot(d.status)} />` ~400)

- [ ] **Step 1: Map `stalled` in `getDepositStatusDot`**

```typescript
function getDepositStatusDot(status: string | null): { variant: StatusDotVariant; label: string } {
  const resolved = status ?? "claimed";
  if (resolved === "ready" || resolved === "claimed") return { variant: "confirmed", label: "Confirmed" };
  if (resolved === "failed") return { variant: "failed", label: "Failed" };
  if (resolved === "stalled") return { variant: "stalled", label: "Retrying" };
  if (resolved === "pending") return { variant: "pending", label: "Pending" };
  return { variant: "processing", label: DEPOSIT_STATUS_CONFIG[resolved]?.label ?? "Processing" };
}
```

- [ ] **Step 2: Add a subtext helper for time-in-state**

Add near `getDepositStatusDot`:

```typescript
// Subtext so a slow-but-healthy deposit reads as progress, not failure.
function getDepositStatusSubtext(d: DepositRecord): string | null {
  const status = d.status ?? "";
  const confs = d.btcMeta?.confirmations ?? null;
  if ((status === "confirming" || status === "sweeping") && confs != null) {
    return `${confs} confirmation${confs === 1 ? "" : "s"}`;
  }
  if (status === "stalled") {
    return "retrying";
  }
  return null;
}
```

> If `DepositRecord` exposes a richer confirmations field (e.g. `confirmationsFromHeight(d.btcMeta?.depositBlockHeight, btcTip)` as used in `transfers-tab.tsx`/`shield-details.tsx`), prefer that live value and render `${confs}/${REQUIRED_CONFIRMATIONS}`. Use whichever field already exists on the type — do not add a new backend field.

- [ ] **Step 3: Render the subtext beside the badge**

At the `<StatusDot ... />` call site (~400), wrap with the subtext:

```tsx
            <div className="flex flex-col items-end gap-0.5">
              <StatusDot {...getDepositStatusDot(d.status)} />
              {getDepositStatusSubtext(d) && (
                <span className="text-[11px] text-gray">{getDepositStatusSubtext(d)}</span>
              )}
            </div>
```

> Match the surrounding markup — if the StatusDot is already inside a flex cell, only add the subtext `<span>`, do not introduce a conflicting wrapper.

- [ ] **Step 4: Typecheck + build**

Run: `cd web && bunx tsc --noEmit && bun run build`
Expected: no new type errors; build succeeds.

- [ ] **Step 5: Commit**

```bash
git add web/src/app/explorer/components/deposits-tab.tsx
git commit -m "feat(explorer): show Retrying for stalled deposits + confirmations subtext"
```

---

## Task 7: Full verification

**Files:** none (verification only)

- [ ] **Step 1: Backend test suite**

Run: `cargo test -p zkbtc`
Expected: PASS, including the 5 new/updated tests from Tasks 1-3. No `failed` is set while `retry_count < max_retries`.

- [ ] **Step 2: Web typecheck + build**

Run: `cd web && bunx tsc --noEmit && bun run build`
Expected: clean.

- [ ] **Step 3: Manual smoke (optional, via E2E runbook)**

Per `docs/superpowers/prompts/2026-06-10-e2e-full-cycle-verification.md` Phase 8: induce a transient sweeper error (e.g. stop esplora at `:3002` briefly) and confirm the deposit shows `Retrying` (amber), not `Failed`, and recovers after backoff.

- [ ] **Step 4: Final commit (if any uncommitted verification fixups)**

```bash
git add -A
git commit -m "test: verify stalled vs failed deposit status end-to-end"
```

---

## Self-Review notes

- **Spec coverage:** enum+helpers (Task 1) ✓; retry-pool routing (Task 2) ✓; cycle error routing + exhaustiveness (Task 3) ✓; API string (Task 4) ✓; web variant (Task 5) ✓; web mapping + subtext (Task 6) ✓; tests (Tasks 1-3, 7) ✓; lazy backfill = no migration task (by design) ✓.
- **Type consistency:** `mark_stalled(String)`, `can_retry(u32)→bool`, `DepositStatus::Stalled`, `StatusDotVariant` `"stalled"`, label `"Retrying"` used consistently across tasks.
- **Known soft spots flagged inline:** `DepositRecord::new` signature, exact StatusDot call-site markup, and the web confirmations field name are the three places to match existing code rather than assume.
