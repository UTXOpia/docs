# Dev-mode test signer for browser-driven E2E — Design

**Date:** 2026-06-16
**Status:** Approved (pending spec review)
**Goal:** Let an automated browser agent (`agent-browser`) drive the full UTXOpia
user flow — deposit → transfer → redeem → withdraw — through the real web frontend
on **both Solana and Sui**, by replacing human-only wallet signing with headless
dev wallets, without altering any production signing path.

---

## 1. Problem & scope

A headless browser agent cannot complete the signatures the flow requires:

- **BTC deposit** — PSBT signed via UniSat / sats-connect extension popup.
- **SPL/Coin shield** — Solana wallet-adapter popup, or Privy passkey (WebAuthn).
- **Sui shield** — `window.suiWallet` extension popup, or zkLogin (Google OAuth).

`transfer`, `unshield`, and `redeem` *submission* are already relay-based (HTTP
POST, no signature) and need no help. The blocker is purely the signing surfaces
plus the deterministic identity needed to scan notes.

**In scope:** a dev-only signer that satisfies the app's existing wallet
interfaces so the agent drives the normal UI; deterministic UTXOpia identity;
per-chain `agent-browser` E2E scripts.

**Out of scope (unchanged dependency):** BTC deposit and BTC redeem still require
the backend stack to be running (deposit-tracker, BTC light client, esplora/BTC
node, redemption service, Ika MPC). The dev signer removes the popup, not the
infra requirement. Token loop (shield → transfer → unshield) needs only public
RPC + the deployed relay.

---

## 2. Architecture & guardrail

A single opt-in module at `web/src/lib/dev-signer/`, activated **only** when
`NEXT_PUBLIC_DEV_SIGNER === "1"`. A client-only `<DevSigner/>` component mounts
inside `Providers`; the Solana piece is registered in the wallet-adapter list.
When the flag is absent or any other value, the module is fully inert — no
production code path is touched, and the dev wallets do not exist.

**Guardrail — defense in depth:**

1. **Flag gate.** `NEXT_PUBLIC_DEV_SIGNER === "1"` is the sole entry point. Default
   off. The `<DevSigner/>` mount and `DevSolanaWalletAdapter` registration are
   both conditional on it.
2. **Mainnet refusal.** On activation the module asserts the resolved network is
   not Solana `mainnet-beta` nor Sui `mainnet`; if it is, it throws on load and
   the app refuses to start. Dev signer + mainnet is impossible by construction.
3. **Loud banner + throwaway keys.** A console banner marks every session as a
   dev-signer session. Keys are documented as throwaway, pre-funded test keys
   only — never real funds.

---

## 3. Components (one file per surface)

| Surface | Existing app interface | Dev shim | Lib used |
|---|---|---|---|
| Solana tx | `@solana/wallet-adapter` (`PhantomWalletAdapter`) in `providers.tsx` | `DevSolanaWalletAdapter extends BaseSignerWalletAdapter` — auto-connect, `signTransaction`/`sendTransaction` with env Solana keypair; added to the `wallets` array | `@solana/web3.js` |
| Sui tx | `window.suiWallet` (`signAndExecuteTransactionBlock`) via `getBrowserSuiWallet()` in `lib/sui/client.ts` | inject `window.suiWallet` shim that signs the PTB with env Ed25519 key and executes via `SuiClient` | `@mysten/sui` |
| BTC PSBT | `window.unisat` (`requestAccounts`/`getPublicKey`/`switchChain`/`signPsbt`) in `stores/bitcoin-wallet-store.ts` | inject `window.unisat` shim signing with env BTC key; `walletType:"unisat"` path then broadcasts via esplora unchanged | `@scure/btc-signer` (already a dep) |
| UTXOpia identity | `client.loginWithSeed(seed)` / `deriveKeysFromPasskeySeed` in `stores/utxopia-store.ts` | call the existing seed-login with a fixed env seed → deterministic stealth/notes/nullifiers (scannable) | SDK |

Each shim is small, independent, and only constructs its wallet object — it does
not modify the store, hook, or flow code that consumes it. The Solana adapter
follows the standard wallet-adapter extension pattern so `autoConnect` and
`sendTransaction` behave exactly as a real wallet from the app's perspective.

---

## 4. Key delivery

Four secrets: Solana keypair, Sui Ed25519 key, BTC key, UTXOpia identity seed.
Two supported delivery paths:

- **Runtime injection (primary, for the agent).** The browser agent sets
  `window.__UTXOPIA_DEV_KEYS = { solana, sui, btc, utxopiaSeed }` before app load
  (or via a known `localStorage` key the module reads on mount). Keys never enter
  the JS bundle.
- **Env fallback (manual local runs).** `NEXT_PUBLIC_DEV_SOLANA_SK`,
  `NEXT_PUBLIC_DEV_SUI_SK`, `NEXT_PUBLIC_DEV_BTC_WIF`, `NEXT_PUBLIC_DEV_UTXOPIA_SEED`.
  Bundled, but only in a dev build the guardrail forbids on mainnet.

Accounts are pre-generated and **pre-funded** (BTC UTXOs on regtest/testnet,
SPL/Coin balances on devnet/testnet). An ops helper prints the four addresses to
fund and (optionally) verifies balances before a run.

---

## 5. Data flow (app logic unchanged)

The agent drives the real UI:

1. **Connect** → dev wallet auto-connects (Solana adapter `autoConnect`; BTC/Sui
   shims respond to the existing connect calls).
2. **Shield / deposit** → dev wallet auto-signs the chain tx (Solana/Sui) or PSBT
   (BTC). For BTC this also exercises the esplora broadcast path.
3. **Transfer / unshield / redeem** → in-browser WASM proof + relay POST; no
   signature. (BTC redeem additionally needs backend + Ika up.)
4. **Note scanning** → deterministic UTXOpia seed means deposited notes are found
   and spendable across steps.

---

## 6. Testing & deliverables

- `agent-browser` E2E script per chain under `web/` (or `ops/`):
  - **Phase A — token loop** (shield → transfer → unshield), Sui testnet + Solana
    devnet. Minimal infra; the first green milestone.
  - **Phase B — BTC legs** (BTC deposit, redeem) once the backend/Ika/BTC stack is
    confirmed up (reuse `ops/scripts/check-devnet-regtest-infra.ts` as preflight).
- A small unit test asserting the guardrail **throws on mainnet** when the flag is
  on, and that the module is inert when the flag is off.
- No production signing path is modified; the flag is the only entry point. This
  is verifiable by grepping that every dev-signer reference is flag-gated.

---

## 7. Risks & mitigations

- **Accidental prod enablement** → mainnet-refusal assert + default-off flag +
  banner; dev-signer files import nothing into prod bundles unless flagged.
- **Bundled keys** → prefer runtime injection; env fallback only for local dev
  builds that cannot target mainnet.
- **Wallet-adapter API drift** → `DevSolanaWalletAdapter` extends the official
  `BaseSignerWalletAdapter` base class rather than reimplementing the interface.
- **BTC-leg infra flakiness** → Phase B gated behind an explicit infra preflight;
  Phase A delivers value independently.

---

## 8. Open items for implementation plan

- Exact mount point for `<DevSigner/>` (inside `Providers`, before
  `StoreHydration`) and ordering vs. wallet-adapter `autoConnect`.
- Whether the UTXOpia seed login is triggered automatically on mount or via a
  dev-only UI affordance the agent clicks.
- Sui shim gas handling for the "unsigned-kind" PTB (set sender + gas before sign).
- Location of the `agent-browser` scripts and the funded-account ops helper.
