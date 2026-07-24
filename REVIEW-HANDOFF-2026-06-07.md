# Review & Audit Handoff — 2026-06-07

Consolidates all changes made this session so a human reviewer / external auditor
can verify them. Goal context: `GOAL.md`. Audit: `docs/security/AUDIT-2026-06-07.md`.
Sui pool design: `docs/superpowers/specs/2026-06-07-sui-spl-shielded-pool-design.md`.

---

## A. Security-audit fixes (22 of 26 findings)

All verified (circuits 20 tests · Move 71 · solana 118 · backend 169 · SDK 500+).

| Finding | Fix location | Note for reviewer |
|---|---|---|
| **C-1** double-spend | `circuits/circom/joinsplit.circom` | Railgun pattern: path bits derived from `leavesIndices` via `Num2Bits`; `pathIndices` input removed. **Changes the R1CS → trusted setup must be regenerated.** |
| **C-2** unspendable auth-sig notes | `sdk/.../keys.ts` `deriveKeysFromAuthSignature` (now async) | Overrides spending keypair with circomlibjs EdDSA derivation. Round-trip + sign/verify test added. |
| **C-3** disclosure binding | `circuits/circom/range_sum_template.circom`, `range_sum_16.circom` | Same pattern as C-1. Also changes R1CS for those circuits. |
| **H-1** value inflation | (none — closed by C-1 + on-chain nullifier dedup) | Verified both chains reject duplicate nullifiers within a tx. |
| **H-2** Sui transact unbound params | `sui/.../transact.move`, new `bound_params.move` | Binds public input 1; cross-language vector locked (Move ≡ SDK). |
| **H-3 + L-2** cross-token cancel mint | solana `state/redemption.rs` (+token_id), `redeem.rs`, `cancel_redemption.rs`; backend `client.rs` (DataSize 138); SDK `explorer.ts` | RedemptionRequest grew 106→138 bytes. |
| **H-5** auditor scope | `sdk/.../auditor.ts` | Intersect, not override. |
| **H-6** backend prod gate | `backend/src/config.rs`, `main.rs` | Fail-closed single-key on mainnet (3 layers). |
| **M-1** Sui chain_id | `bound_params.move`, SDK `bound-params.ts` | 103→784. |
| **M-2** Sui multi-batch reorg | `sui/.../btc_light_client.move` | Re-canonicalize ancestry; regression test added. |
| **M-3/M-5** spoofable rate-limit IP | web `rate-limit.ts`, backend `middleware.rs` | Right-most XFF hop. |
| **M-4** rate-limiter cleanup | backend `middleware.rs` | Scheduled cleanup loop. |
| **M-6** verify input validation | web `verify/route.ts` | txid/blockHeight validation + ChadBuffer cleanup on failure. |
| **M-7** signer auth (partial) | ops `signer-server.ts` | Bearer-token auth + loopback bind. **Sighash reconstruction still TODO.** |
| **L-4** scan commitment check | `sdk/.../stealth.ts` | Unconditional commitment check. |
| **L-5** taproot default key | `sdk/.../taproot.ts` | Refuse generator key. |
| **L-6** prover temp perms | `sdk/.../prover/web.ts` | os.tmpdir 0700 / 0600. |
| **L-7** zkLogin JWT verify | web `zklogin/salt/route.ts` | RS256 + JWKS + exp/aud. |
| **L-8** auditor file perms | ops `auditor/issue.ts` | 0600/0700. |
| **L-10** a11y label | web `auth-modal.tsx` | (prior session) |

**Deferred (with rationale):** L-1 (mandatory PoolConfig — risks deposit flows), L-3 (slot u64 — layout churn for a decades-away issue), L-9 (ops argv — non-exploitable ops harness), H-4 done but `H-4` re-auth UX needs live validation.

## B. Sui SPL shielded pool (new feature)

New custody code — **highest review priority.**

- New: `sui/.../token_registry.move` (typed `Coin<T>` vaults, `shield`/`unshield`/`register_token`/`claim_fees`), `bound_params::{sui_token_id, unshield_hash}`, `pool` token-registry binding, `events`/`errors` additions.
- Hardening applied post-review: verifier one-VK-per-`(N,M)` (`contains_variant`), tree-full asserts, `total_shielded >= amount` guard, `register_token` limit validation, `fees_claimed` event.
- SDK: `sdk-sui` shield/unshield/register builders + `sui-token-registry.ts`; `createSuiUnshieldBoundParams`.
- Web: Sui token-picker shield + sponsored-gas unshield flows; relay unshield path.
- Verified: `sui move build` clean, 71 Move tests; SDK tsc + cross-language vector test; web tsc (only the 3 known vendored-SDK errors).

**Reviewer focus for token_registry.move:** value conservation (`total_shielded == vault Balance`), type-safety of vaults, fee segregation, burn-commitment binding, all gates run before any `balance::split`.

## C. Solana SPL pool
Already hardened (reference for Sui). One gap fixed: `register_token.rs` limit validation + `InvalidTokenConfig` error. 118 tests pass.

---

## D. Human/external-only checklist (the goal's finish line)

1. **Human-review** the Sui custody code (§B) + the C-1/C-3 circuit diffs.
2. **Trusted-setup regen** for C-1/C-3 → register new VKs (Solana `VkRegistry`, Sui verifier) → update SDK `vkHashes`.
3. **Republish `@utxopia/sdk`** to GitHub `main` → `bun install` in web (carries C-2 + H-2/M-1 SDK pieces; clears the 3 vendored-SDK tsc errors). NOTE: the web's `node_modules/@utxopia/sdk` was hand-synced this session for local verification — it is throwaway, replaced on install.
4. **Independent audits:** ZK circuit (proprietary 3-key model) + Move/Solana custody (incl. new Sui pool).
5. **Finish M-7:** server-side sighash reconstruction in `signer-server.ts`.
6. **Deploy (spec §10):** register SUI + USDC, bind `TokenRegistry`, configure sponsored-gas relayer, timelock/burn `UpgradeCap`.

## E. Remaining code items I can still do (not gated)
- Nullifier `vector`→`Table` (Sui `nullifier.move`; Solana already O(1) via per-nullifier PDAs).
- `claim_fees` structured event on Solana (parity with Sui).
- Web token-picker for the Solana SPL pool (productize sub-project B).
- Deferred lows L-1/L-3/L-9 if accepted.
