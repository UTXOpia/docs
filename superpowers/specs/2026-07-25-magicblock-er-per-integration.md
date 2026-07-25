# MagicBlock ER / PER integration plan

## Goal

Use MagicBlock without changing UTXOpia's core privacy model.

UTXOpia privacy remains based on:

- local proof generation
- JoinSplit proofs
- commitments
- nullifiers
- independent commitment trees
- viewing keys and selective disclosure

MagicBlock is an execution layer:

- **ER** makes shielded transfers faster and more payment-like.
- **PER** keeps institution policy, admission, and settlement metadata private.

Tor is intentionally out of scope for v1. Network privacy can be added later through optional private gateways, private RPC, or Tor-style submission paths.

## Product split

### Public pool

Use for permissionless users.

- Public admission.
- Anyone can shield, transact, unshield, or redeem subject to normal protocol checks.
- ZK hides sender, recipient, amount, and graph.
- ER is optional acceleration.
- No institution policy is required.

Recommended execution:

```text
User creates proof locally
    -> submits TRANSACT / UNSHIELD / REDEEM through ER lane
    -> ER executes quickly
    -> final state settles to Solana
```

### Institution pool

Use for funds, OTC desks, compliance-aware users, or institution settlement.

- Admission is auditor-gated.
- Shield/deposit requires institution or auditor approval.
- Auditor viewing key is configured at pool level.
- Disclosure is scoped to the institution domain.
- PER is used for private admission, policy, and settlement metadata.

Recommended execution:

```text
User/institution creates note + proof locally
    -> PER evaluates private institution policy
    -> auditor-gated COMPLETE_DEPOSIT_PERMISSIONED / SHIELD_PERMISSIONED succeeds
    -> JoinSplit transfer remains ZK-based
    -> Solana-visible state remains nullifiers + commitments
```

## ER vs PER responsibilities

ER should solve:

- low-latency shielded transfers
- better activity/balance update timing
- gasless or sponsored transaction UX
- real-time payment feel
- faster settlement loops for public shielded transfers

ER should not be trusted for:

- hiding plaintext transfer data
- hiding sender/receiver/amount if UTXOpia leaks them
- compliance policy privacy
- institution metadata privacy

PER should solve:

- private admission checks
- institution policy execution
- auditor approval workflows
- private balance/payment metadata
- OTC or institution settlement session metadata
- compliance-scoped disclosure coordination

PER should not replace:

- JoinSplit proof soundness
- nullifier uniqueness
- commitment binding
- Merkle root validation
- viewing-key model

## MagicBlock docs-aligned integration path

MagicBlock ER is not only a faster RPC endpoint. The docs describe an account lifecycle:

```text
delegate PDA -> execute in ER -> commit state -> optionally undelegate PDA
```

For UTXOpia this means ER/PER support requires program-level hooks for the writable state accounts that move during a shielded flow.

Relevant writable accounts:

- pool state
- commitment tree
- nullifier PDA(s)
- token config / fee state
- redemption request / queue state where applicable
- permissioned-pool auditor state where applicable

The safest v1 ER scope is therefore narrower than "all private transfers":

```text
ER v1:
  TRANSACT only, while tree/nullifier state is delegated as an atomic cluster.

ER later:
  SHIELD / UNSHIELD / REDEEM after custody, token-vault, and fee-account delegation are proven safe.
```

Magic Router is the correct frontend/backend transaction path once accounts may be delegated. Standard Solana blockhash handling can fail because delegated accounts and base-layer accounts can have different blockhash progression. The SDK/backend integration should use MagicBlock's router libraries rather than manually swapping only the RPC URL.

Recommended client adapters:

- `@magicblock-labs/ephemeral-rollups-kit` for the SDK's `@solana/kit` path.
- `@magicblock-labs/ephemeral-rollups-sdk` or `magic-router-sdk` for web3.js/server-side paths.

Recommended router defaults:

```text
Magic Router devnet:
  https://devnet-router.magicblock.app
  wss://devnet-router.magicblock.app
```

Recommended validator selection:

```text
Public ER:
  use nearest regional validator for latency.

Institution PER:
  use TEE validator.
```

Do not add these packages until the exact SDK path is chosen for the caller:

- SDK package currently uses `@solana/kit`.
- Web app has both `@solana/kit` and `@solana/web3.js`.
- Backend uses Rust Solana clients and may need a server-side router/gateway boundary instead of direct package use.

## PER access-control mapping

MagicBlock PER access control is based on permission accounts and member flags. The important flags for UTXOpia are:

- authority/update permission settings
- view transaction logs
- view balance changes
- view transaction message data
- view account signatures

Map these to UTXOpia roles:

```text
Pool authority:
  permission authority
  can delegate / revoke / update member flags

Auditor:
  can view policy-relevant logs/message data for the institution pool
  cannot spend funds

Institution operator:
  can approve admission / settlement sessions
  cannot view unrelated public pool activity

User:
  can submit their own shielded proof
  cannot view global institution metadata
```

UTXOpia's `auditor_viewing_pubkey` remains the cryptographic disclosure path. PER permissions are an execution/privacy boundary, not a replacement for viewing-key disclosure.

## Private Payments API fit

MagicBlock Private Payments is the fastest path if the product is simple SPL private payments.

UTXOpia should not replace its shielded pool with Private Payments, because UTXOpia already has:

- BTC bridge custody flow
- JoinSplit notes
- nullifier set
- multi-asset shielded accounting
- delegated viewing keys
- Solana/Sui parity goals

Best fit:

```text
Use Private Payments API as a demo/comparison path or future lightweight SPL-only rail.
Use ER/PER integration for the core UTXOpia shielded pool.
```

Pitch language:

> We are not asking MagicBlock to replace our shielded pool with Private Payments. We want to integrate the ER/PER account lifecycle into our existing ZK pool, while evaluating Private Payments as a faster SPL-only product surface.

## Privacy non-leakage rules

ER and PER integration must not introduce a second data plane that leaks what the ZK layer hides.

Never place the following in public calldata, program logs, analytics, ordinary backend logs, ER submission metadata, or PER debug traces:

- plaintext note secrets
- plaintext transfer amount
- sender wallet identity beyond what the Solana signature model requires
- recipient identity
- decrypted auditor ciphertext
- viewing keys
- KYC decision details
- institution membership metadata
- OTC counterparty metadata
- user IP address or device fingerprint tied to a proof/nullifier

Acceptable public data:

- Merkle root
- nullifier hash
- output commitment
- proof bytes
- token/domain identifiers required for verification
- encrypted auditor ciphertext or ciphertext reference
- final Solana signature / settlement status

## Current repo fit

The Solana program already has the first permissioned-pool building blocks:

- `PoolState.flags`: `permissioned`, `auditor_frozen`, and other pool flags.
- `PoolState.auditor`.
- `PoolState.auditor_viewing_pubkey`.
- `INITIALIZE_PERMISSIONED`.
- `COMPLETE_DEPOSIT_PERMISSIONED`.
- `SHIELD_PERMISSIONED`.
- auditor setters for frozen state and viewing key.

This means the first PER pitch can be built around the existing permissioned pool, not a new protocol.

## Multi-tree / multi-domain model

The clean long-term model is:

```text
PrivacyDomain {
  domain_id
  commitment_tree
  pool_state
  admission_policy
  execution_mode
  auditor
  auditor_viewing_pubkey
}
```

Example domains:

```text
Public Pool
- permissionless
- ER optional

Institution Pool
- auditor-gated or allowlisted
- PER
- institution-specific limits and compliance policy
```

Important privacy tradeoff:

```text
one large tree = larger anonymity set
many small trees = cleaner policy isolation, smaller anonymity sets
```

UTXOpia should not create many trees by default. Create a new tree only when the public/institution policy boundary is real.

## Current Solana constraint

The current Solana program uses a single global pool PDA seed:

```rust
PoolState::SEED = b"pool_state"
```

The commitment tree PDA supports tree rotation by index, but that is not the same as multiple independent privacy domains. Rotation is for capacity; domains are for separate policy and anonymity sets.

Therefore, there are two implementation paths.

### Option A: multiple program deployments

Fastest path for a MagicBlock prototype.

Deploy separate program instances for:

- public pool
- institution pool

Benefits:

- minimal code changes
- clean operational separation
- quick MagicBlock demo path

Costs:

- more deployments
- duplicated admin/config
- weaker long-term composability
- SDK must route by program ID

### Option B: pool domain refactor

Better long-term architecture.

Refactor Solana seeds to include a `domain_id`:

```text
pool_state = PDA("pool_state", domain_id)
commitment_tree = PDA("commitment_tree", domain_id, tree_index)
nullifier = PDA("nullifier", domain_id, nullifier_hash)
token_config = PDA("token_config", domain_id, token_id)
redemption = PDA("redemption", domain_id, request_id)
```

Benefits:

- one program supports many privacy domains
- clean SDK routing
- institution pools can be created without new deployments
- PER/ER mode becomes pool-level configuration

Costs:

- state layout and account-seed migration
- broad SDK/backend/indexer changes
- circuit bound-params must bind `domain_id`
- more tests required

## Required privacy binding

Every Solana JoinSplit proof must bind the actual pool that verifies it. V1 uses
the existing `boundParamsHash` public input, so it does not change the circuit,
proving keys, verification keys, commitments, or Merkle tree layout:

```text
operation_hash = existing transfer | unshield | redeem bound-params hash

domain_separator =
  SHA256(
    "UTXOPIA_DOMAIN_V1"
    || chain_id_le_u64
    || solana_program_id
    || pool_state_address
    || domain_kind
  ) mod BN254_Fr

domain_kind = 0x00 (public) | 0x01 (institution)

bound_params_hash = Poseidon(domain_separator, operation_hash)
```

The program derives `domain_kind` from the actual `PoolState.permissioned` flag.
It never trusts a client-supplied domain label. Therefore, even if two trees
temporarily have the same Merkle root, a proof created for one pool cannot be
replayed against the other pool or another program deployment.

V1 migration rules:

- Existing notes, commitments, roots, circuits, proving keys, and verification
  keys remain valid.
- Unsubmitted proofs and cached `boundParamsHash` values created before V1 must
  be regenerated.
- Deploy the Solana program before, or atomically with, SDK/Web V1. A V1 client
  is intentionally incompatible with the old verifier.
- BTC deposit OP_RETURN already binds deposits to
  `(program_id, pool_state, mint)` through its pool tag.

Future requirement: if one Solana program supports multiple independently
addressed pools that share a nullifier-record namespace, include a stable
`domain_id` in nullifier derivation/PDA seeds (and, if cross-domain note
portability is not desired, commitment derivation). That is a circuit and state
migration and is not part of V1.

## Cross-domain transfer rule

Do not represent cross-domain movement as a normal private transfer.

Correct model:

```text
Domain A:
  spend old note
  publish nullifier

Domain B:
  create new commitment
  apply Domain B admission policy
```

This is effectively a private burn-and-mint across privacy domains. It needs explicit proof binding and accounting rules.

## V1 implementation plan

### Phase 1: ER for public private transfers

Objective: make existing shielded transfer UX faster without changing privacy assumptions.

Scope:

- Route `TRANSACT` through MagicBlock ER where supported.
- Keep proof generation local.
- Submit only current public inputs: roots, nullifiers, commitments, proof bytes, and required account data.
- Add SDK execution-mode selection:

```ts
executionMode: "solana" | "er"
```

- Add frontend copy/state for fast confirmation vs final settlement.
- Keep all existing Solana execution as fallback.

Non-goals:

- no Tor
- no new privacy claims
- no plaintext transfer metadata in ER request bodies or logs

### Phase 2: PER for institution pool

Objective: make the existing permissioned pool institution-ready.

Scope:

- Use `INITIALIZE_PERMISSIONED` for the institution pool.
- Use `COMPLETE_DEPOSIT_PERMISSIONED` and `SHIELD_PERMISSIONED`.
- PER handles private admission/policy evaluation before sending the Solana instruction.
- Institution sponsor pays fees.
- Auditor viewing key is required at pool initialization.
- Auditor freeze remains an emergency control.

Policy examples:

```text
KYC passed
institution member active
asset allowed
amount within pool limits
auditor approval valid
viewing ciphertext present
settlement session not expired
```

Solana-visible output should remain limited to:

```text
commitment
nullifier
tree root
pool/domain identifiers
proof verification result
minimal encrypted auditor ciphertext reference
```

### Phase 3: multi-domain pool support

Objective: support multiple independent privacy domains in one program.

Scope:

- Add `domain_id` to pool state and all relevant PDA seeds.
- Bind `domain_id` in circuit public inputs.
- Update SDK builders to require domain selection.
- Update backend indexer to track roots/nullifiers by domain.
- Update frontend to show pool/domain context.

Recommended initial domains:

```text
public
institution
```

## Backend and SDK changes

SDK:

- Add `PrivacyDomainConfig`.
- Add execution mode selection: `solana`, `er`, `per`.
- Add domain-aware instruction builders.
- Add domain-aware note scanning and nullifier derivation.
- Prevent cross-domain proof reuse.

Backend:

- Index commitments by domain.
- Index nullifiers by domain.
- Track active roots by domain.
- Avoid storing plaintext proof/session metadata.
- Add institution sponsor support.
- Add PER policy adapter boundary.

Frontend:

- Show selected pool/domain clearly.
- Do not market ER as privacy.
- Label institution pools separately from public pools.
- Show final-settlement state separately from fast ER confirmation.

## MagicBlock application pitch

Short version:

> UTXOpia is a ZK shielded settlement layer for BTC and Solana assets. We want to integrate MagicBlock ER to make permissionless shielded transfers real-time, and PER to power institution-grade private pools with auditor-gated admission, private policy execution, and compliance-scoped disclosure.

Technical version:

> UTXOpia already has commitments, nullifiers, JoinSplit proofs, stealth addressing, and a permissioned Solana pool with auditor viewing keys. MagicBlock ER is a fit for low-latency proof execution, while PER is a fit for private institution policy and settlement metadata. Our goal is to keep Solana-visible state minimal while using MagicBlock for faster execution and private institutional workflows.

## Success criteria

ER prototype:

- existing `TRANSACT` works through ER
- no plaintext amount/sender/recipient enters logs or request metadata
- fallback Solana path remains available
- frontend shows fast confirmation and final settlement distinctly

PER prototype:

- permissioned shield/deposit works with auditor policy
- institution sponsor pays fees
- auditor viewing key/ciphertext flow remains intact
- PER policy can reject admission without leaking rejection details on-chain

Multi-domain prototype:

- public and institution domains maintain separate roots
- JoinSplit proofs are bound to program, pool, and public/institution kind
- SDK rejects submission parameters for the wrong Solana domain
- indexer tracks activity per domain

## MagicBlock reference docs

- Native Rust / Pinocchio ER integration: https://docs.magicblock.gg/pages/ephemeral-rollups-ers/how-to-guide/rust-program
- ER quickstart: https://docs.magicblock.gg/pages/ephemeral-rollups-ers/how-to-guide/quickstart
- Local ER development and validator identities: https://docs.magicblock.gg/pages/ephemeral-rollups-ers/how-to-guide/local-development
- Magic Router overview: https://docs.magicblock.gg/pages/ephemeral-rollups-ers/introduction/magic-router
- Magic Actions client / router examples: https://docs.magicblock.gg/pages/ephemeral-rollups-ers/magic-actions/client
- PER quickstart: https://docs.magicblock.gg/pages/private-ephemeral-rollups-pers/how-to-guide/quickstart
- PER access control and member flags: https://docs.magicblock.gg/pages/private-ephemeral-rollups-pers/how-to-guide/access-control
