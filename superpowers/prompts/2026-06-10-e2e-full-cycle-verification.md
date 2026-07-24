# PROMPT — UTXOpia full-cycle verification (Solana + Sui + BTC bridge, devnet-regtest)

> Paste this whole file into a fresh Claude Code session at the repo root
> (`/Users/zeusnetwork/projects/utxopia`). It is written as agent instructions:
> run each phase, assert the result, **STOP on the first red**, and capture every
> address / txid / program ID to a run log. Do not skip a phase; later phases
> depend on earlier ones.

---

You are verifying a clean, controlled **deposit → transfer → withdraw** cycle on
**both chains** plus the **BTC bridge**, with the **backend indexer** staying in
sync. Target env: **devnet + regtest hybrid** (`UTXOPIA_NETWORK=devnet-regtest`).

Design + success criteria: `docs/superpowers/specs/2026-06-10-e2e-deposit-transfer-withdraw-verification-design.md`.

## Operating rules

- Start a run log at `ops/scripts/.e2e-run-$(date +%Y%m%d-%H%M%S).md`. Append a
  PASS/FAIL line per phase with the artifacts it produced.
- After each command, **assert** the stated expected result before continuing. On
  failure: capture stderr + relevant logs (`docker logs utxopia-backend-hybrid`,
  Solana tx logs, Sui effects), write FAIL to the log, and **STOP**. Do not run
  dependent phases.
- Never touch mainnet. Authority keypair: `KEYPAIR_PATH` (default
  `~/.config/solana/johnny.json`); pool authority is `RELAYER_KEYPAIR`.
- Ports: hybrid tracker host `:3020`→container `:3001`; regtest esplora host `:3002`.
  Scripts use `BACKEND_URL=http://localhost:3020`.

---

## Phase 0 — Preflight & clean slate

1. Tools present: `solana cargo-build-sbf bun jq sui docker` — fail fast if any
   missing.
2. Balances: authority SOL on devnet > 5; if low, `solana airdrop`.
3. Bring up regtest BTC esplora:
   `docker compose -f ops/docker-compose.regtest.yml up -d` → assert `:3002`
   responds.
4. **DB clean — pick the mode for this run (see "DB-clean modes" below) and record
   which you used.** Default: full wipe for a deterministic empty run.
5. Reset Solana/BTC-LC state in `ops/scripts/devnet-regtest-state.json` if (and
   only if) you are redeploying — note the coupling hazard: a re-genesised regtest
   chain orphans the on-chain light client, so resetting one means resetting both.

**DB-clean modes** (the user asked for a "fetch this deposit only" option):
- **Full wipe (default, deterministic):** `docker compose -f ops/docker-compose.hybrid.yml down`
  then `docker volume rm utxopia_tracker-data-hybrid` (confirm exact volume name via
  `docker volume ls | grep tracker-data-hybrid`). Indexer rebuilds from genesis-lookback.
- **Scoped fetch (incremental — fetch only the new deposit):** keep the volume,
  but constrain the scan window so only the new deposit is picked up:
  set `DEPOSIT_SCAN_LOOKBACK_BLOCKS` to the current regtest tip height (so older
  blocks are skipped) when starting the tracker in Phase 5. Use this when you only
  want to validate one fresh deposit against existing state, not a from-scratch run.

Assert: regtest up, balances OK, chosen DB state confirmed empty/scoped. Log it.

## Phase 1 — Trusted setup (proof keys)

```bash
cd circuits
bash scripts/setup.sh --tier1            # Hermez ptau 2^18 + per-variant phase-2 zkey/vkey
# verify each produced key:
#   npx snarkjs zkey verify build/<c>/<c>.r1cs build/ptau/powersOfTau28_hez_final_18.ptau build/<c>/<c>.zkey
node scripts/export-vk-rust.js <variant>  # for each variant the on-chain verifier needs
UTXOPIA_CIRCUITS_DIR=$(pwd) bun --cwd ../sdk/packages/sdk run copy-circuits
```
Assert: `build/*/*.vkey.json` present and `zkey verify` returns OK for each.

## Phase 2 — Deploy Solana programs (fresh)

```bash
cd ops
./scripts/deploy-devnet.sh --close-old --yes
# phases 0..8: prereq → build → deploy → init pool → register VK → BTC LC → Ika DKG → sync env → summary
```
Assert: phase 8 summary prints new `UTXOPIA_PROGRAM_ID`, `BTC_LIGHT_CLIENT_PROGRAM_ID`,
`UTXOPIA_ZKBTC_MINT`. Capture all to the run log + `devnet-regtest-state.json`.
(If reusing an existing deploy, use `--skip-deploy`; if reusing Ika dWallet,
`--skip-dkg`.)

## Phase 3 — Deploy Sui package (fresh)

```bash
cd sui-programs
sui client switch --env <devnet-or-testnet>   # match the design's Sui target
bun run scripts/deploy.ts                      # publishes contracts, writes packageId to state
bun run scripts/init.ts                         # pool/global init
bun run scripts/init-token-registry.ts          # token registry
bun run scripts/register-vkey.ts                # on-chain VK(s), ≤2x2 catalog
```
Assert: packageId + registry object IDs captured. Cross-check VK hash matches
Phase 1 output.

## Phase 4 — Init & register (Solana hybrid pool)

```bash
cd ops
bun run scripts/init-devnet-regtest.ts          # mint, vaults, INITIALIZE, 19 vk hashes, zkBTC token
bun run scripts/register-vk-hashes.ts           # idempotent re-assert of vk hashes
RELAYER_KEYPAIR=<path> bun scripts/register-hybrid-spl.ts   # USDC + USDT into hybrid pool
BTC_NETWORK_ID=3 BTC_API_URL=http://localhost:3002/regtest/api bun run scripts/init-btc-light-client.ts
```
Assert: pool_state + commitment_tree exist; TokenConfig PDAs for zkBTC/USDC/USDT
exist; BTC LC initialized at the regtest genesis/tip.

## Phase 5 — Backend clean + start (indexer)

```bash
cd ops
docker compose -f docker-compose.hybrid.yml up --build -d
docker compose -f docker-compose.hybrid.yml logs -f &   # watch
curl -s http://localhost:3020/api/tree/status            # health
```
Assert: tracker container healthy on `:3020`; `/api/tree/status` returns current
root + leaf count matching on-chain; indexer DB reflects the chosen Phase-0 clean
mode (empty for full wipe, or only-new-window for scoped).

## Phase 6 — Cycle A: Solana SPL (shield → transfer → withdraw)

1. Fund a test wallet: `RELAYER_KEYPAIR=<path> bun ops/scripts/mint-spl.ts <wallet> USDC <amt>`.
2. **Shield (deposit):** build + submit the shield via SDK (`buildShieldInstructionData`
   path; see `ops/scripts/topup-all.ts` for the stealth+shield pattern). Assert
   commitment lands: tree leaf count +1, root advances, indexer shows the leaf.
3. **Transfer:** generate a JoinSplit proof (real circuit from Phase 1) and submit.
   Assert: nullifier(s) recorded, new output commitment(s) in tree, indexer synced,
   and a re-submit of the same nullifier is **rejected** (no double-spend).
4. **Withdraw (unshield):** unshield to a public ATA. Assert: tokens received,
   nullifier consumed, indexer reflects the withdraw.

Use the SDK e2e tests as oracles where helpful:
`bun --cwd sdk/packages/sdk run test:e2e:devnet` (and `:split`, `:nullifier`, `:tree`).

## Phase 7 — Cycle B: Sui (parity)

```bash
cd sui-programs
SUI_PKG=<packageId> bun run scripts/regtest-flow.ts     # circuit-backed deposit→…→redeem
# or scripts/live-transact.ts for the live transact path
```
Constraint: stay within the Sui ≤2×2 public-input cap; let the SDK split larger
transfers. Assert the same shield/transfer/withdraw invariants as Phase 6 on the
Sui objects + indexer.

## Phase 8 — Cycle C: BTC bridge (regtest, auto-broadcast)

1. Derive deposit target + OP_RETURN for a stealth address:
   `bun ops/scripts/deposit-for-stealth.ts utxo:<hex> --network devnet-regtest`.
2. **Auto-broadcast on regtest** (no manual wallet): fund + send the deposit tx via
   the regtest node's RPC/esplora at `:3002` and mine confirmations
   (`generatetoaddress`), so the flow is hands-off.
3. Tracker detects → waits confirmations → sweeps to pool/Ika Taproot address.
   Assert sweep tx appears.
4. **SPV proof:** `bun ops/scripts/verify-deposits.ts <sweep_or_deposit_txid>` →
   commitment lands on Solana with npk + ephemeral_pub.
5. Recipient scans, shields, then **redeems** (FROST/Ika signing). Assert BTC paid
   out to a regtest address and tracker DB marks redeemed.

**Status-semantics assertion (user concern):** while waiting on confirmations or
when the regtest chain isn't advancing, the deposit must report **`confirming` /
`pending`**, NOT `failed`. `failed` is only valid for a genuinely invalid/dropped
tx. If you observe a stalled-but-valid deposit showing `failed`, record it as a
**FAIL with a status-mapping bug note** (candidate fix in the indexer/explorer
status mapping — `backend/src/deposit_tracker/` + the web explorer status badge).

## Phase 9 — Indexer reconciliation

- Indexer commitment/event count **==** on-chain commitment count (Solana + Sui).
- `bun ops/scripts/verify-deposits.ts` reports no orphaned/unverified deposits.
- `bun --cwd sdk/packages/sdk run test:e2e:tree` passes (root parity).
Assert all three. Any mismatch → FAIL.

## Phase 10 — Report

Write the final PASS/FAIL table to the run log: per phase, status + key artifacts
(program IDs, package ID, mints, deposit/sweep/redeem txids, final roots, indexer
counts). Then summarize to the user.

**Reminder (do not silently skip):** the web app will NOT see the new VKs/CDN until
`@utxopia/sdk` is republished to GitHub (GOAL.md gate). State this in the report if
any web-facing verification was expected.
