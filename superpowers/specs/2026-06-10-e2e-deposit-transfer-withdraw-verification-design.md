# E2E Deposit→Transfer→Withdraw Verification — Design

**Date:** 2026-06-10
**Status:** Approved (brainstorm)
**Target env:** devnet + regtest hybrid (`UTXOPIA_NETWORK=devnet-regtest`)
**Scope:** Solana SPL pool + Sui pool + Bitcoin bridge + backend indexer — full controlled cycle
**Deliverable executor:** a fresh Claude Code session, autonomously, self-verifying
**BTC deposit:** auto-broadcast on regtest (no manual wallet step)

---

## Objective

Prove a clean, controlled **deposit → transfer → withdraw** cycle works end-to-end
on **both chains** and through the **BTC bridge**, with the **backend indexer**
staying in sync, starting from concrete init code: trusted setup regen, fresh
program deploys, backend wipe, token registration, then three independent cycles
and a reconciliation pass.

This is a verification *runbook* — not new product code. Its companion prompt
(`docs/superpowers/prompts/2026-06-10-e2e-full-cycle-verification.md`) is the
runnable artifact.

## Success criteria

A run PASSES only if **all** hold:

1. Trusted setup regenerated; on-chain VK hashes match `circuits/build/*/*.vkey.json`
   and SDK `vkHashes`.
2. Fresh Solana program + BTC light client + Sui package deployed; program IDs
   captured to the run log.
3. Backend indexer started from an empty DB (`events.db`, `deposits.db` wiped) and
   reaches `/api/tree/status` healthy.
4. **Cycle A (Solana SPL):** shield → JoinSplit transfer → unshield completes;
   commitment tree root advances, nullifier recorded, no double-spend possible,
   indexer reflects all three.
5. **Cycle B (Sui):** parity run completes with ≤2×2 client-side splitting; same
   on-chain + indexer assertions.
6. **Cycle C (BTC bridge):** regtest BTC deposit auto-broadcast → tracker sweep →
   SPV proof verified on Solana → shielded → redeemed → BTC paid out to a regtest
   address; tracker DB and on-chain agree.
7. **Reconciliation:** indexer event count == on-chain commitment count;
   `verify-deposits.ts` clean; SDK `test:e2e:tree` passes.
8. Final report: per-phase PASS/FAIL table with all addresses, txids, program IDs.

Any red phase → **STOP**, capture diagnostics, do not proceed to dependent phases.

## Phase inventory (maps to real repo commands)

| # | Phase | Anchors |
|---|-------|---------|
| 0 | Preflight / clean slate | tool checks; `ops/docker-compose.regtest.yml up -d`; wipe `tracker-data-hybrid` volume; reset `ops/scripts/devnet-regtest-state.json`; balances |
| 1 | Trusted setup | `circuits/scripts/setup.sh --tier1`; verify zkeys; `export-vk-rust.js`; SDK `copy-circuits` |
| 2 | Deploy Solana | `ops/scripts/deploy-devnet.sh --close-old` (phases 0–8) |
| 3 | Deploy Sui | `sui-programs/scripts/deploy.ts` → `init.ts` → `init-token-registry.ts` → `register-vkey.ts` |
| 4 | Init / register (Solana) | `init-devnet-regtest.ts`; `register-vk-hashes.ts`; `register-hybrid-spl.ts`; `init-btc-light-client.ts` (BTC_NETWORK_ID=3 regtest) |
| 5 | Backend clean + start | rebuild `docker-compose.hybrid.yml` (tracker :3020); confirm fresh DB; `/api/tree/status` |
| 6 | Cycle A — Solana SPL | `mint-spl.ts` → shield → JoinSplit transfer → unshield; assert root/nullifier/indexer |
| 7 | Cycle B — Sui | `sui-programs/scripts/regtest-flow.ts` / `live-transact.ts`; same assertions |
| 8 | Cycle C — BTC bridge | `deposit-for-stealth.ts` + regtest auto-broadcast → tracker sweep → `verify-deposits.ts` → shield → redeem (FROST/Ika) → assert payout |
| 9 | Indexer reconciliation | indexer vs on-chain counts; `verify-deposits.ts`; SDK `test:e2e:tree` |
| 10 | Report | PASS/FAIL table + captured artifacts |

## Known gates / hazards (carried into the prompt)

- **SDK republish gate (GOAL.md):** web vendors `@utxopia/sdk`; new vkHashes + CDN
  config don't reach the web until `@utxopia/sdk` is republished to GitHub. The
  cycle itself runs via scripts/SDK locally, but flag this if web verification is
  attempted.
- **Hybrid regtest/devnet coupling (memory):** rebuilding the regtest Docker chain
  orphans on-chain LC + deposit state. Phase 0 must reset both together or Phase 8
  SPV verification will fail against a re-genesised chain.
- **Sui 8-input cap (memory):** Sui Groth16 ≤8 public inputs → circuit catalog
  limited to ≤2×2; the SDK splits larger transfers. Cycle B must stay within this.
- **Authority/keypair:** pool authority is `RELAYER_KEYPAIR` (per
  `ops/scripts/lib/common.ts`); deploy authority defaults to
  `~/.config/solana/johnny.json` (`KEYPAIR_PATH`).
- **Ports:** hybrid tracker is host `:3020` → container `:3001`; regtest esplora is
  host `:3002`. `BACKEND_URL` for scripts = `http://localhost:3020`.

## Out of scope

- testnet4 (non-regtest) BTC path — regtest only, for hands-off control.
- Web app verification (gated on SDK republish) — noted but not executed.
- New circuit variants, permissionless registration (per GOAL.md non-goals).
