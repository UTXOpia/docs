# Solana Programs — Security Remediation (2026-06-14)

Follow-up to [`AUDIT-2026-06-07.md`](./AUDIT-2026-06-07.md). Covers the `utxopia` and
`btc-light-client` Pinocchio programs. All 17 fixes below compile clean (`cargo build-sbf`,
0 warnings). Test status: **utxopia 64 + btc-light-client 7 host unit tests**, plus **4 mollusk
SVM integration tests** — all passing.

## Regression tests

Host unit tests (in-crate, run via `cargo test`):
- **Nullifier double-spend** — `utils/crypto.rs` (5 `is_canonical_fr` boundary cases) +
  `instructions/joinsplit_common.rs` (2: `parse_prefix` accepts canonical / rejects `0xff..`).
- **Redemption skim** — `instructions/complete_redemption.rs` (4: anti-skim predicate vs raw
  tx blobs — recipient/pool/OP_RETURN allowed, attacker output + change-without-pool rejected).
- **PoW / difficulty** — `btc-light-client/utils/difficulty.rs` (4: unseeded→0, backwards
  timestamp no-ease, saturating retarget, timespan clamp).

SVM integration tests (isolated crate `programs/svm-tests`, mollusk; excluded from the
workspace so its agave deps don't perturb the program crates — run with
`cargo test --manifest-path programs/svm-tests/Cargo.toml` after `cargo build-sbf`):
- **Cross-token mint** — `complete_deposit` returns `InvalidPDA` for a substituted token_config;
  accepts the canonical `["token_config", zkbtc_mint]` PDA.
- **Finality** — `verify_transaction` rejects a block above `finalized_height`; verifies (creates
  the VerifiedTransaction PDA) once the block is finalized.

Scope of this pass: (1) port the Sui-side fixes to Solana, (2) the Solana-only findings
from the fresh review, (3) the btc-light-client consensus redesign.

## 1. Sui-parity fixes (ported to Solana)

| # | Issue | Sev | Fix | Location |
|---|-------|-----|-----|----------|
| 1 | Nullifier non-canonical double-spend | High | Reject nullifiers `>= BN254_Fr` at parse (canonical-form check) before they seed the dedup PDA | `utils/crypto.rs::is_canonical_fr`, `instructions/joinsplit_common.rs` |
| 2 | token_config not PDA-bound on mint paths | High | Re-derive `["token_config", zkbtc_mint]` and assert match | `instructions/complete_deposit.rs`, `instructions/verify_deposit.rs` |
| 3 | verify_deposit credited wrong output | Med | Credit the npk-proven deposit output value, not the sweep's first output | `instructions/verify_deposit.rs` |
| 4 | 100%-fee deposit DoS | Med | `deposit/withdrawal_fee_bps < MAX_FEE_BPS (10000)` at init | `constants.rs`, `instructions/initialize.rs` |
| 5 | complete_redemption value-skim | **MAJOR** | Every output must be recipient / validated pool-change-script / OP_RETURN | `instructions/complete_redemption.rs` |
| 6 | complete_redemption inputs-not-reserved | Med | Tx must spend exactly the reserved UTXOs (per-UTXO outpoint check + input-count match) | `instructions/complete_redemption.rs` |
| 7 | complete_redemption status gate | Low | Require `Processing` (not the `total_input_sats==0` side-effect) | `instructions/complete_redemption.rs` |

Confirmed already-safe on Solana (no change): fee-cap proof-replay (uses `const MAX_FEE_SATS`),
cross-token *cancel* (PDA-bound + stored token_id), PoolConfig-omitted deposit (mandatory),
tree-rotation cap (authority-gated successor guards).

## 2. Solana-only findings (fresh review)

| # | Issue | Sev | Fix | Location |
|---|-------|-----|-----|----------|
| 8 | VK registry mutable (single-key forge) | **Critical** | One-way `freeze` flag (reserved byte, layout unchanged); `update` rejected once frozen; new `FREEZE_VK_REGISTRY` instruction (disc 16) | `state/vk_registry.rs`, `instructions/init_vk_registry.rs`, `lib.rs`, `error.rs` |
| 9 | Light-client accounts not PDA-pinned | High | Re-derive & assert canonical `["verified_tx", block_hash, txid]` and `["btc_light_client"]` PDAs | `state/verified_tx_reader.rs` (helpers) + 3 consumers |
| 10 | Merkle CVE-2012-2459 (duplicate child) | High | Reject `sibling == current` in proof walk | `btc-light-client/instructions/verify_transaction.rs` |
| 11 | 64-byte tx / node ambiguity | Med | Reject `tx_size == 64` | `btc-light-client/instructions/verify_transaction.rs` |
| 13 | CHAIN_ID misconfig | Low | `compile_error!` on contradictory `mainnet` + dev features; documented mainnet-build requirement | `constants.rs` |

**Operational:** the VK freeze is one-way and per-(N,M)-registry. Production flow: deploy →
register/iterate VKs → `FREEZE_VK_REGISTRY` on every variant before mainnet.

## 3. btc-light-client consensus redesign

| # | Issue | Sev | Fix | Location |
|---|-------|-----|-----|----------|
| C1 | PoW difficulty bypass (unseeded chain) | **Critical** | `initialize` requires `initial_bits`+`epoch_start` (mainnet/testnet4); `extend_blockchain` rejects unseeded `expected_bits` and enforces `bits == required_bits` unconditionally | `instructions/initialize.rs`, `instructions/extend_blockchain.rs` |
| C2 | Fork-choice / timestamp manipulation | High | Retarget timespan via `saturating_sub`; testnet4 min-difficulty guarded `timestamp > parent_timestamp`; chainwork now derives from enforced `bits` | `utils/difficulty.rs` |
| C3 | Confirmations vs attacker-extendable tip; reorg exposure | High | `verify_transaction` requires `block_height <= finalized_height` (canonical + buried ≥6) | `instructions/verify_transaction.rs`, `state/light_client.rs` |
| M1 | `reinitialize` chain-head backdoor | High | New `mainnet` feature compiles `reinitialize` out of production builds | `Cargo.toml`, `lib.rs`, `instructions/mod.rs` |

### Behavioral / deployment impacts
- **Build btc-light-client with `--features mainnet` for production** (drops `reinitialize`).
- **`initialize` (mainnet/testnet4) now requires difficulty params.** Checkpoint at an epoch
  boundary, or pass the correct `epoch_start_time` (first-block-of-epoch timestamp).
- **`verify_transaction` now needs finality** (block ≤ tip−6). Relayer must extend the chain
  ~6 blocks past the relevant block before deposits/redemptions verify; affects regtest/devnet
  E2E timing (regtest skips PoW but still needs the burial).

### Residual limitations (NOT fixed; tracked)
- **Median-time-past (MTP) not enforced** — full MTP needs the 11 preceding headers as accounts
  per batch (architectural). C1's difficulty enforcement makes chainwork forgery infeasible
  regardless, so this is hardening, not an active exploit.
- **No active consume-time re-validation** of a VerifiedTransaction against a same-height reorg
  beyond the 6-block finality assumption (deeper reorgs require out-working the honest chain —
  standard SPV trust model).

## Remaining audit-readiness gaps
1. ~~Adversarial regression tests for the high-severity fixes~~ — **done** (see Regression
   tests above): nullifier double-spend, cross-token mint, redemption skim, PoW, finality.
   Still uncovered by a dedicated test: the VK freeze (covered by review only).
2. MTP enforcement (above) if the trust model requires it.
3. Cross-check the still-open items in `AUDIT-2026-06-07.md` for components outside the
   Solana programs (circuits C-1 double-spend, sdk C-2 key derivation, etc.).
