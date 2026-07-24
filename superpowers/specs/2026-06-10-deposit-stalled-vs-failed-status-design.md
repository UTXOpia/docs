# Deposit status: distinct `Stalled` vs terminal `Failed` — Design

**Date:** 2026-06-10
**Status:** Approved (brainstorm)
**Scope:** Backend deposit tracker + event-indexer API + web explorer badge
**Branch:** `main` (per user)

---

## Problem

`DepositTrackerService::process_cycle` (`backend/src/deposit_tracker/service.rs:1194`)
calls `record.mark_failed(e)` on **any** `TrackerError::Sweeper(_)` or
`TrackerError::Verifier(_)` during a processing cycle — including transient,
retryable errors (RPC hiccup, esplora unreachable on a stalled regtest/testnet
chain, SPV headers not yet relayed).

The deposit *does* auto-recover: `retry_failed_operations`
(`service.rs:468`) resets `Failed` records with `retry_count < max_retries` back
to a resume status with exponential backoff. But during that window the deposit
**reports `failed`** to the explorer — which reads as terminal and alarming, even
though it is mid-retry and will recover.

A deposit merely waiting on confirmations (slow/stalled chain) already stays
`Confirming`/`SweepConfirming` — that part is correct. The bug is specifically:
**a retryable error is surfaced as terminal `failed`.**

## Goal

Introduce a non-terminal `Stalled` state. `Failed` becomes terminal-only (retries
exhausted). The explorer distinguishes "temporarily stuck, retrying" from "dead",
and shows time-in-state so a slow-but-healthy deposit reads as progress.

## Non-goals

- No change to sweep/verify/retry *timing*, thresholds, or `max_retries`.
- No SQLite schema migration (status is a string column).
- No active startup backfill of existing `failed` rows (lazy: next cycle re-routes).

## Design decisions (locked)

- **Split methods:** add `mark_stalled(error)`; keep `mark_failed(error)` as
  terminal-only. The call site chooses based on `retry_count < max_retries`. This
  keeps `mark_failed` honest rather than overloading it with retry awareness.
- **Lazy backfill:** no migration pass. A pre-existing `failed` row that is still
  retryable gets re-routed to `stalled` the next time its cycle errors (or stays
  `failed` if it never errors again — acceptable, it is already terminal-looking).

## Changes

### 1. `backend/src/deposit_tracker/types.rs`
- Add `Stalled` variant to `DepositStatus` (placed after `Claimed`, before
  `Failed`).
- Wire into `Display` (`"stalled"`), `FromStr` (`"stalled"`), serde snake_case
  (automatic via existing `#[serde(rename_all = "snake_case")]`).
- Add `mark_stalled(&mut self, error: String)`: sets `error`, status `Stalled`,
  `touch()`. Does **not** increment retry (retry increment stays in
  `reset_for_retry`).
- `mark_failed` unchanged (terminal).
- `can_retry`: a record is retryable when `status == Stalled` (not `Failed`) and
  `retry_count < max_retries`.

### 2. `backend/src/deposit_tracker/service.rs`
- Call site `~1194`: on `Sweeper`/`Verifier` error, re-fetch fresh, then:
  `if fresh.retry_count < self.config.max_retries { fresh.mark_stalled(e) } else { fresh.mark_failed(e) }`.
  Guard still skips `Claimed | Failed` (and now also `Stalled` is fine to overwrite
  with a newer error).
- `retry_failed_operations` / `get_failed_for_retry`: pull the retry pool from
  `Stalled` rows. `Failed` is no longer auto-retried.
- `get_failed_deposits` semantics: keep returning truly-`Failed`; add/adjust a
  `get_stalled_deposits` if a caller needs the retry pool. Manual `retry_deposit`
  may still force a `Failed` row back into the pipeline (operator override).
- Anywhere matching `Ready | Claimed | Failed` as "do not process" (e.g.
  `service.rs:1237`, `1277`): leave `Failed` terminal; `Stalled` IS processed
  (it's active), so it must NOT be added to those terminal guards.

### 3. `backend/src/deposit_tracker/sqlite_db.rs`
- `get_by_status` / `get_failed_for_retry` queries: include `'stalled'` where the
  retry pool is selected.
- No schema change. Update test fixtures at `~694`/`698` to cover `Stalled`.

### 4. `backend/src/event_indexer/routes.rs:903`
- Add `DepositStatus::Stalled => "stalled"` to the status-string match so the
  explorer API emits it.

### 5. `web/src/app/explorer/components/shared.tsx`
- Add `"stalled"` to `StatusDotVariant` (amber/processing-family color, distinct
  from red `failed`).

### 6. `web/src/app/explorer/components/deposits-tab.tsx`
- `getDepositStatusDot`: `stalled → { variant: "stalled", label: "Retrying" }`;
  `failed` stays `{ variant: "failed", label: "Failed" }` (now only terminal).
- **Time-in-state subtext** under the badge:
  - while `confirming`/`sweep_confirming`: `"{confirmations}/{required} confirmations"`
    (use existing `confirmations` / `sweep_confirmations`).
  - while `stalled`: `"retrying · last checked {relative(updated_at)}"`.
  - Pull from fields already on the deposit record (`confirmations`, `updated_at`).
  - If a required-confirmations constant isn't already exposed to the web, surface
    it via the existing deposit payload or a config constant — do not hardcode.

## Tests

- `types.rs`: `mark_stalled` sets `Stalled` + error; `mark_failed` stays terminal;
  `can_retry` true for `Stalled` under `max_retries`, false at/over it and for
  `Failed`.
- `service.rs` (or integration): a `Sweeper` error with `retry_count < max` →
  `Stalled` (never `Failed`); with `retry_count >= max` → `Failed`. A `Stalled`
  row is picked up by `retry_failed_operations` and resumes.
- `sqlite_db.rs`: `Stalled` round-trips through Display/FromStr persistence; retry
  pool query returns `Stalled` not `Failed`.

## Success criteria

1. A transient sweeper/verifier error with retries remaining sets `stalled`, never
   `failed`.
2. `failed` is set only when `retry_count >= max_retries`.
3. `Stalled` rows are auto-retried; `Failed` rows are not (manual override aside).
4. Explorer shows `Retrying` (amber) for stalled and `Failed` (red) only for
   terminal, with confirmations / last-checked subtext.
5. All backend tests pass (`cargo test`); web typechecks/builds.
6. (Cross-link) E2E runbook Phase 8 status-assertion now validates this fix instead
   of flagging it: `docs/superpowers/prompts/2026-06-10-e2e-full-cycle-verification.md`.
