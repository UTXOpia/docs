# Sui SPL Shielded Pool — Design Spec

**Date:** 2026-06-07
**Sub-project A** of "general SPL shielded pool, both chains, Sui first."
**Status:** approved design → implementation.

## 1. Goal & context

Solana already ships a general multi-token shielded pool: `shield` (lock SPL →
commitment), `unshield` (JoinSplit proof → release SPL), `register_token`,
per-token vaults (`TokenConfig`), and SDK/web support. Sui is BTC-only
(`btc_deposit`, `redemption`, `transact`). This spec brings Sui to parity: a
generic `Coin<T>` shield/unshield + admin-curated token registry, so the same
privacy pool works on Sui.

The privacy core is **unchanged and reused**: `commitment_tree`, `nullifier`,
`verifier`, `transact` (private transfer is already token-agnostic), and
`bound_params`. BTC keeps its own SPV/Ika path. The Groth16 circuit is unchanged
(token-agnostic; `token` is any field element).

## 2. Decisions (locked)

- **Independent per chain.** A Sui note is created and spent on Sui; no cross-chain notes.
- **Admin-curated registry.** An `AdminCap` holder registers each `Coin<T>`. Keeps anonymity sets dense; blocks malicious/rebasing/fee-on-transfer coins.
- **One registry, type-keyed dynamic fields** for vault storage.
- **v1 tokens:** SUI + native USDC only (dense anonymity sets). More later by admin.
- **Fees:** segregated `Balance<T>` (never commingled with user reserves), admin-claimable.

## 3. Sui advantages leveraged

Security:
- **Type-parameter vaults** — `unshield<USDC>` cannot name the `SUI` balance; the H-3 cross-token class is structurally impossible (compile-time).
- **Linear `Balance<T>`** — value conservation enforced by the type system; `total_shielded` can't drift from real reserves.
- **Segregated fee `Balance<T>`** — user-unshieldable funds are exactly the vault balance; a fee bug can't pay fees out as a withdrawal.
- **`AdminCap` capability** — authority is a held object, not a stored pubkey.
- **Timelocked/eventually-burned `UpgradeCap`** (deploy requirement) — a key compromise can't hot-swap vault logic.

UX:
- **Single-PTB shield** — one signature, no approve step (PTB splits the exact `Coin<T>` and calls `shield<T>` atomically).
- **Sponsored `unshield` (gas station)** — relayer pays gas; recipient needs zero SUI and their address never pays gas (less linkage).
- **zkLogin onboarding** — reuse the (now signature-verified) zkLogin salt route.
- **On-chain `CoinMetadata`** — read decimals/symbol at registration; no hand-entered config drift.

## 4. New module: `token_registry.move`

Shared object bound to `Pool` via the companion pattern (`set_token_registry_id` +
`assert_token_registry`).

```
public struct TokenRegistry has key { id: UID, registered: u64 }

// dynamic fields, keyed by phantom type T:
struct VaultKey<phantom T>  has copy, drop, store {}   // → Balance<T>   (user reserves)
struct FeeKey<phantom T>    has copy, drop, store {}   // → Balance<T>   (protocol fees)
struct ConfigKey<phantom T> has copy, drop, store {}   // → TokenCfg

public struct TokenCfg has store {
    token_id: u256,        // Poseidon(reduce_to_field(sha2_256(type_name)), 0)
    decimals: u8,
    min_deposit: u64,
    max_deposit: u64,
    deposit_cap: u64,
    total_shielded: u64,   // MUST equal balance::value(VaultKey<T>)
    fee_bps: u16,          // applied on both shield and unshield → FeeKey<T>
    enabled: bool,
}
```

### Functions

```
public fun register_token<T>(
    cap: &AdminCap, pool: &Pool, registry: &mut TokenRegistry,
    metadata: &CoinMetadata<T>,          // decimals/symbol read on-chain
    min_deposit: u64, max_deposit: u64, deposit_cap: u64, fee_bps: u16,
)
```
- `pool::assert_admin(cap, pool)`. Abort if `ConfigKey<T>` already exists.
- `token_id = bound_params::sui_token_id<T>()` (see §5). Add `ConfigKey<T>` (enabled=true), `VaultKey<T> = balance::zero<T>()`, `FeeKey<T> = balance::zero<T>()`. `registered += 1`. Emit `TokenRegistered`.

```
public fun shield<T>(
    pool: &Pool, registry: &mut TokenRegistry, tree: &mut CommitmentTree,
    npk: vector<u8>, ephemeral_pub: vector<u8>, coin: Coin<T>, clock: &Clock,
)
```
- `pool::assert_not_paused`, `pool::assert_token_registry(pool, id(registry))`.
- Read `ConfigKey<T>`: assert `enabled`; `amount = coin.value()`; assert `min ≤ amount ≤ max`; assert `total_shielded + amount ≤ deposit_cap`.
- `fee = amount * fee_bps / 10000`; `net = amount − fee`; assert `net > 0`.
- `commitment = Poseidon(reduce_to_field(npk), token_id, net as u256)`; `leaf = commitment_tree::insert_commitment_bytes(tree, pool_id, commitment_be)`.
- `bal = coin::into_balance(coin)`; split `fee` into `FeeKey<T>`, merge remainder into `VaultKey<T>`. `total_shielded += net`.
- Emit a stealth announcement (`events`, `ANNOUNCEMENT_TYPE_DEPOSIT`) with ephemeral_pub, encrypted/raw amount, commitment, leaf_index, token_id. (Closes the Sui "missing StealthAnnounced" gap.)

```
public fun unshield<T>(
    pool: &Pool, registry: &mut TokenRegistry, tree: &mut CommitmentTree,
    nullifiers: &mut NullifierRegistry, vk_registry: &VerifyingKeyRegistry,
    n_inputs: u8, n_outputs: u8, n_public_outputs: u8,
    vk_hash, public_inputs, proof_points,
    nullifiers_in: vector<vector<u8>>, commitments_out: vector<vector<u8>>,
    stealth_data: vector<vector<u8>>,
    amounts: vector<u64>, recipients: vector<address>, clock, ctx,
)
```
- Mirror Solana `unshield.rs` + Sui `transact.move`/`redemption.move`:
  - assert companions pinned; lengths consistent; `recipients.length == amounts.length == n_public_outputs (1..3)`.
  - bind public input 1 = `bound_params::unshield_hash(recipients, &stealth_data)` (§5).
  - history-aware root check (index 0); `verifier::verify_join_split(...)`; assert.
  - record each nullifier; insert the first `n_outputs − n_public_outputs` (tree) commitments into the tree.
  - for each public output `k`: assert `commitments_out[tree_count + k] == Poseidon(0, token_id, amounts[k])`; `fee_k = amounts[k] * fee_bps / 10000`; `net_k = amounts[k] − fee_k`; split `fee_k`→`FeeKey<T>`, `net_k`→`Coin<T>` to `recipients[k]`; `total_shielded −= amounts[k]`.

```
public fun claim_fees<T>(cap: &AdminCap, pool: &Pool, registry: &mut TokenRegistry, recipient: address, ctx)
```
- admin-gated; withdraw all of `FeeKey<T>` to `recipient` as `Coin<T>`.

`pool.move`: add `token_registry_id: Option<ID>`, `set_token_registry_id`, `assert_token_registry`.

## 5. token_id & bound_params additions (`bound_params.move`)

```
public(package) fun sui_token_id<T>(): u256
// = poseidon(reduce_to_field(sha2_256(type_name::get<T>().into_string().into_bytes())), 0)

public(package) fun unshield_hash(recipients: &vector<address>, stealth_data: &vector<vector<u8>>): vector<u8>
// SHA256( treeNumber(4=0) ‖ flag(1=unshield) ‖ recipientsHash(32=sha256(concat addr bytes)) ‖ chainId(8 LE=784) ‖ stealthHash(32) ) mod r
```
The SDK must compute `sui_token_id` and `unshield_hash` identically (cross-language vector test, like the `transfer_hash` parity test already in place).

## 6. SDK (`sdk-sui` + `sdk`)

- `sui-adapter.ts`: `buildRegisterTokenTransaction<T>`, `buildShieldTransaction<T>` (single PTB: `coin::split` exact amount → `shield`), `buildUnshieldTransaction<T>` (sponsored-gas compatible).
- Sui token-registry reader: parse `TokenRegistry` dynamic fields (`ConfigKey<T>`) into `SupportedToken[]`; `deriveSuiTokenId(coinType: string): bigint` matching §5.
- `bound-params.ts`: `createSuiUnshieldBoundParams(recipients, stealthHash)` + export the Sui chain id constant (already `SUI_BOUND_CHAIN_ID = 784n`).

## 7. Web

- Extend `shield-flow.tsx` to a Sui token picker: list registered tokens (registry reader) + wallet `Coin<T>` balances; shield via the adapter PTB (one signature).
- Add a Sui unshield flow (amount + recipient → proof via existing prover → relay; sponsored gas).
- Reuse the existing Sui relay route pattern.

## 8. Non-goals (v1)

No cross-chain notes. No permissionless registry. No new N×M variants (orthogonal,
post-deploy; Sui stays ≤2×2 with client-side splitting). No rebasing/fee-on-transfer
coins (break the `shield amount == minted note` invariant; excluded by the allowlist).

## 9. Testing

Move (`tests/token_registry_tests.move`):
- `register_token` happy path + duplicate-registration abort.
- `shield`: commitment value correct; respects min/max/cap; fee math; `total_shielded == vault value`; announcement emitted.
- `unshield`: proof gate (mocked verifier as in `redemption_tests`), burn-commitment check, vault release, `total_shielded` decrement, `FeeKey` accrual.
- **cross-token safety**: a value-conservation test documenting that `unshield<A>` cannot touch `B`'s vault (type-level), and that `total_shielded` always equals the live `Balance` value.

SDK: a cross-language test pinning `sui_token_id(SUI)` and an `unshield_hash` vector, asserted in **both** a Move test and a TS test (mirror the existing `transfer_hash` parity lock).

## 10. Deploy requirements

- Register v1 tokens (SUI, USDC) via `register_token`.
- Bind `TokenRegistry` to the pool (`set_token_registry_id`).
- Configure the relayer for sponsored `unshield` gas.
- Timelock or burn the package `UpgradeCap`.
- (Cross-cutting, from the audit) trusted-setup/VK currency, independent ZK audit before mainnet.
