# SDK & Frontend Migration — Ika-only PoolConfig (Pinocchio cleanup)

Consumer-facing migration notes for the SDK (`@utxopia/sdk`), the web app, and
ops scripts after the Solana program's pre-launch Pinocchio cleanup. The
program-internal spec lives at
[`solana-programs/docs/SDK_FRONTEND_MIGRATION.md`](../solana-programs/docs/SDK_FRONTEND_MIGRATION.md);
this document records the **client changes that were implemented** and what
downstream consumers must do to stay compatible.

## TL;DR

- `PoolConfig` is **Ika-only**, **129 bytes**, and no longer contains
  `group_pub_key`. FROST is gone.
- Deposit-address derivation uses **`PoolConfig.ika_dwallet_xonly_pubkey`** as
  the Taproot internal key — there is no FROST fallback.
- `set_pool_config` (disc `2`) takes a strict payload (no `group_pub_key`).
- `complete_deposit` (disc `11`) requires `pool_config` at **account 14**.
- `verify_deposit` (disc `25`) requires `pool_config` at **account 13** (only
  exercised when a deposit tx is supplied; this path is dormant — see below).

## SDK (`@utxopia/sdk`)

| Change | Detail |
| --- | --- |
| `NetworkConfig.groupPubKey` | **Removed.** Use `ikaDwalletXOnlyPubkey`. |
| `initConfig({ groupPubKey })` | **Removed** from the overrides type. |
| `pickCustodyInternalKey(config)` | Now **Ika-only** — throws if `ikaDwalletXOnlyPubkey` is unset/all-zero (previously fell back to FROST). |
| `createNonInteractiveDeposit(meta, key, …)` | 2nd arg renamed `groupPubKey → custodyInternalKey` (pass the pool's x-only key). |
| `buildSetPoolConfigInstructionData(...)` | **New.** Builds the strict disc-2 payload. |
| `parsePoolConfig(data)` | **New.** Parses the 129-byte account (disc `0x0a`). |
| Constants | `POOL_CONFIG_DISCRIMINATOR`, `POOL_CONFIG_LEN` (129), `POOL_SCRIPT_MAX_LEN` (34) exported. |

> **Publish coupling:** the web app and ops scripts depend on
> `github:UTXOpia/utxopia-sdk#main`, **not** the local monorepo `sdk/`. Local SDK
> edits only reach those consumers after publishing to GitHub and reinstalling.

### `set_pool_config` payload (strict)

```
disc(1=2) + pool_script_len(1) + pool_script(1..=34)
  + ika_dwallet(32) + ika_dwallet_xonly_pubkey(32) + cpi_authority_bump(1)
```

`group_pub_key` must **not** be sent — the program rejects the wrong length.

### `PoolConfig` layout (129 bytes, fixed offsets)

```
disc(1)@0  pool_script_len(1)@1  pool_script(34)@2
ika_dwallet(32)@36  ika_dwallet_xonly_pubkey(32)@68
cpi_authority_bump(1)@100  reserved(28)@101
```

## Web

- `chain-environment.ts` / `network-config.ts`: dropped `groupPubkey` (field +
  type + test assertion).
- Faucet (`/api/faucet/regtest`) and `/api/verify` deposit completion are
  **Ika-only**. `/api/verify` now includes `utxo_record` (12), `token_config`
  (13), and `pool_config` (14) on `complete_deposit`, and returns **409** early
  if `PoolConfig` is uninitialized.
- New PDA helpers: `derivePoolConfigPDA`, `deriveUtxoRecordPDA`
  (`lib/solana/pdas.ts`).
- Deposit gating: the SDK throws when the Ika key (≈ PoolConfig) is absent, so
  deposit-address derivation fails fast client-side.

## Ops scripts

- `ika-setup/set-pool-config.ts`, `e2e/step1-infra.ts`: emit the strict disc-2
  payload with the Ika fields (step1 previously used disc 27 + `group_pub_key`).
- `complete_deposit` callers add `pool_config` @14: `e2e/step3`, `e2e/step4`,
  `verify-deposits.ts` (also corrected disc `1 → 11` and added accounts 12–14).
  `e2e/step10` already included it.

## Backend (relayer)

The active deposit path (Ika direct-vault → `complete_deposit` disc 11) already
includes `pool_config` @14 — no change needed. The legacy sweep + DepositIntent
path (`send_verify_deposit_with_intent_tx`, disc 25) is **dormant**
(`direct_vault_deposits_enabled()` is hardcoded `true`) and is now
program-incompatible (the program mandates `deposit_tx_size != 0` plus
`pool_config` @13 and a deposit `tx_buffer` @14). It carries a deprecation note;
revive it by uploading the deposit tx and adding those two accounts.

## Verification performed

- SDK: `tsc --noEmit` clean; unit tests pass (9 pre-existing `deriveTaprootAddress`
  generator-key failures are unrelated).
- ops: touched scripts transpile via `bun build`.
- web: `tsc --noEmit` clean (3 pre-existing `network-config` sui-testnet failures
  are unrelated).
- backend: edits are comment-only.
