# Alpha Final Security Remediation

Date: 2026-07-26

Scope: Solana UTXOpia program, SDK, Web relay, and alpha devnet-regtest
deployment.

## Findings

| ID | Severity | Resolution |
| --- | --- | --- |
| 1 | Discussion | Sender memos are disabled on-chain, in the SDK builder, and in the Web relay until a protocol version binds their hash into the proof. Historical memo parsing remains available. |
| 2 | Medium | BTC completion enforces both pool and token-specific deposit limits. |
| 3 | Minor | Token service fees are immutable after registration so pending BTC deposits cannot be repriced retroactively. |
| 4 | Minor | BTC completion rejects notes whose shielded value is zero after fees. |
| 5 | Minor | A configured basis-point fee charges at least one base unit for every nonzero amount. SDK/Web fee previews use the same rule. |
| 6 | Discussion | All zkBTC shield, unshield, BTC deposit, redeem, and cancellation paths synchronize `PoolState.total_shielded` from the canonical zkBTC `TokenConfig`. This also reconciles legacy SPL shields that updated only `TokenConfig`; other token totals remain isolated there. |
| 7 | Critical | Redemption completion binds the burn mint and token config to the token recorded in the request. |
| 8 | Discussion | Redemption requests reject OP_RETURN recipient scripts. Completion applies zero-value OP_RETURN policy before recipient matching. |
| 9 | Medium | The configured pool P2TR script is validated against the Ika x-only custody key. |
| 10 | Minor | Permissioned-pool initialization rejects off-curve auditor signing keys operationally. Instruction 35 lets the pool authority atomically rotate the auditor and viewing key and clears a stale frozen flag. |
| 11 | Discussion | Processing timeout uses wrapping `u32` slot elapsed arithmetic, matching the stored slot representation across the `2^32` boundary. |
| 12 | Major | Redemption completion aggregates all recipient outputs and rejects more than one positive pool change output. |

## Compatibility

- No account layout changes are introduced.
- Shield and unshield now require the pool state account to be writable.
- Token service fee updates through instruction 9 are rejected. Set the fee
  during token registration.
- Sender memo payloads appended to transact are rejected until a proof-bound
  version is introduced.
- Instruction discriminator 35 is added for authority-controlled auditor
  recovery.

## Release Gate

- `cargo test --workspace`
- `cargo build-sbf --features devnet-regtest`
- `cargo test --manifest-path programs/svm-tests/Cargo.toml` against the
  matching default test artifact
- SDK typecheck and full test suite
- Web production build and full test suite
- Backend tests
- Ops and Solana script typechecks
- Verify deployed program authority and program-data account before upgrade
- Verify program binary hash after upgrade
- Read and validate pool, active tree, token config, and pool config accounts
- Run alpha smoke tests for public transfer, unshield, BTC deposit, redemption,
  and permissioned/PER routing before accepting new value
