# Dev-mode Test Signer & Browser E2E — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a flag-gated, mainnet-refusing dev signer that satisfies the web app's existing Solana / Sui / BTC wallet interfaces plus a deterministic UTXOpia identity, so an `agent-browser` script can drive deposit→transfer→redeem→withdraw on both chains through the real UI.

**Architecture:** A single opt-in module `web/src/lib/dev-signer/` activates only when `NEXT_PUBLIC_DEV_SIGNER === "1"` and the resolved network is not mainnet. It installs headless wallets at the same seams the app already reads (`window.unisat`, `window.suiWallet`, a wallet-adapter entry) and seeds the UTXOpia identity via the existing `loginWithSeed` path. No production signing code changes; the flag is the sole entry point.

**Tech Stack:** Next.js (App Router), `bun test`, `@solana/wallet-adapter-base`, `@mysten/sui`, `@scure/btc-signer`, `agent-browser`.

> **Repo note:** this tree is **not** under git (`git rev-parse` fails). Replace every "Commit" step with a **Checkpoint** (stage mentally / leave the working tree clean and runnable). If git is initialized later, convert checkpoints to commits with the shown messages.

> **Spec:** `docs/superpowers/specs/2026-06-16-dev-signer-browser-e2e-design.md`

---

## File Structure

- `web/src/lib/dev-signer/enabled.ts` — flag gate + mainnet-refusal guardrail (pure, testable).
- `web/src/lib/dev-signer/keys.ts` — key loader (runtime `window.__UTXOPIA_DEV_KEYS` → env fallback).
- `web/src/lib/dev-signer/btc-unisat.ts` — `window.unisat` shim.
- `web/src/lib/dev-signer/sui-wallet.ts` — `window.suiWallet` shim.
- `web/src/lib/dev-signer/solana-adapter.ts` — `DevSolanaWalletAdapter`.
- `web/src/lib/dev-signer/identity.ts` — deterministic UTXOpia seed login.
- `web/src/lib/dev-signer/DevSigner.tsx` — client component that wires shims + identity on mount.
- `web/src/lib/dev-signer/index.ts` — barrel: `isDevSignerEnabled`, `devSolanaAdapters()`, `DevSigner`.
- `web/src/app/providers.tsx` — MODIFY: conditionally add adapter + mount `<DevSigner/>`.
- Tests: `web/src/lib/dev-signer/enabled.test.ts`, `keys.test.ts`.
- `ops/scripts/dev-signer-accounts.ts` — print/verify the 4 funded test addresses.
- `web/e2e/token-loop.e2e.ts` — agent-browser Phase A script (both chains).
- `web/e2e/README.md` — how to run, env, infra preflight for Phase B.

---

## Task 1: Guardrail (flag gate + mainnet refusal)

**Files:**
- Create: `web/src/lib/dev-signer/enabled.ts`
- Test: `web/src/lib/dev-signer/enabled.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
// web/src/lib/dev-signer/enabled.test.ts
import { test, expect, afterEach } from "bun:test";
import { isDevSignerEnabled, assertDevSignerSafe } from "./enabled";

afterEach(() => { delete process.env.NEXT_PUBLIC_DEV_SIGNER; });

test("disabled when flag absent", () => {
  expect(isDevSignerEnabled()).toBe(false);
});

test("disabled when flag is not exactly '1'", () => {
  process.env.NEXT_PUBLIC_DEV_SIGNER = "true";
  expect(isDevSignerEnabled()).toBe(false);
});

test("enabled when flag is '1'", () => {
  process.env.NEXT_PUBLIC_DEV_SIGNER = "1";
  expect(isDevSignerEnabled()).toBe(true);
});

test("assertDevSignerSafe throws on any mainnet network id", () => {
  expect(() => assertDevSignerSafe("mainnet")).toThrow();
  expect(() => assertDevSignerSafe("sui-mainnet")).toThrow();
});

test("assertDevSignerSafe passes on dev/test networks", () => {
  expect(() => assertDevSignerSafe("devnet")).not.toThrow();
  expect(() => assertDevSignerSafe("sui-testnet")).not.toThrow();
  expect(() => assertDevSignerSafe("devnet-regtest")).not.toThrow();
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web && bun test src/lib/dev-signer/enabled.test.ts`
Expected: FAIL — `Cannot find module './enabled'`.

- [ ] **Step 3: Write minimal implementation**

```ts
// web/src/lib/dev-signer/enabled.ts
/** Dev signer is opt-in: the flag must be the exact string "1". */
export function isDevSignerEnabled(): boolean {
  return process.env.NEXT_PUBLIC_DEV_SIGNER === "1";
}

/** Refuse to run the dev signer against any mainnet network. Throws on load. */
export function assertDevSignerSafe(networkId: string): void {
  if (networkId.includes("mainnet")) {
    throw new Error(
      `[dev-signer] REFUSING to run on mainnet network "${networkId}". ` +
        `Unset NEXT_PUBLIC_DEV_SIGNER.`,
    );
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && bun test src/lib/dev-signer/enabled.test.ts`
Expected: PASS (5 tests).

- [ ] **Step 5: Checkpoint** (`feat(dev-signer): flag gate + mainnet guardrail`)

---

## Task 2: Key loader

**Files:**
- Create: `web/src/lib/dev-signer/keys.ts`
- Test: `web/src/lib/dev-signer/keys.test.ts`

Shape: runtime injection wins over env fallback.

```ts
export interface DevKeys {
  solanaSecretKeyB58: string;  // base58 64-byte secret key
  suiSecretKey: string;        // suiprivkey1... bech32 or base64 — passed to Ed25519Keypair.fromSecretKey
  btcWif: string;              // WIF private key for the deposit address
  utxopiaSeedHex: string;      // 32-byte hex seed for client.loginWithSeed
}
```

- [ ] **Step 1: Write the failing test**

```ts
// web/src/lib/dev-signer/keys.test.ts
import { test, expect, afterEach } from "bun:test";
import { loadDevKeys } from "./keys";

afterEach(() => {
  delete (globalThis as Record<string, unknown>).__UTXOPIA_DEV_KEYS;
  for (const k of ["NEXT_PUBLIC_DEV_SOLANA_SK","NEXT_PUBLIC_DEV_SUI_SK","NEXT_PUBLIC_DEV_BTC_WIF","NEXT_PUBLIC_DEV_UTXOPIA_SEED"]) delete process.env[k];
});

test("runtime injection takes precedence", () => {
  (globalThis as Record<string, unknown>).__UTXOPIA_DEV_KEYS = {
    solanaSecretKeyB58: "S", suiSecretKey: "U", btcWif: "B", utxopiaSeedHex: "00",
  };
  process.env.NEXT_PUBLIC_DEV_SOLANA_SK = "ENV";
  expect(loadDevKeys()?.solanaSecretKeyB58).toBe("S");
});

test("falls back to env vars", () => {
  process.env.NEXT_PUBLIC_DEV_SOLANA_SK = "S";
  process.env.NEXT_PUBLIC_DEV_SUI_SK = "U";
  process.env.NEXT_PUBLIC_DEV_BTC_WIF = "B";
  process.env.NEXT_PUBLIC_DEV_UTXOPIA_SEED = "00";
  expect(loadDevKeys()?.btcWif).toBe("B");
});

test("returns null when nothing provided", () => {
  expect(loadDevKeys()).toBeNull();
});
```

- [ ] **Step 2: Run — expect FAIL** (`Cannot find module './keys'`).
- [ ] **Step 3: Implement**

```ts
// web/src/lib/dev-signer/keys.ts
export interface DevKeys {
  solanaSecretKeyB58: string;
  suiSecretKey: string;
  btcWif: string;
  utxopiaSeedHex: string;
}

export function loadDevKeys(): DevKeys | null {
  const injected = (globalThis as Record<string, unknown>).__UTXOPIA_DEV_KEYS as
    | DevKeys
    | undefined;
  if (injected?.solanaSecretKeyB58) return injected;

  const sol = process.env.NEXT_PUBLIC_DEV_SOLANA_SK;
  const sui = process.env.NEXT_PUBLIC_DEV_SUI_SK;
  const btc = process.env.NEXT_PUBLIC_DEV_BTC_WIF;
  const seed = process.env.NEXT_PUBLIC_DEV_UTXOPIA_SEED;
  if (sol && sui && btc && seed) {
    return { solanaSecretKeyB58: sol, suiSecretKey: sui, btcWif: btc, utxopiaSeedHex: seed };
  }
  return null;
}
```

- [ ] **Step 4: Run — expect PASS** (3 tests).
- [ ] **Step 5: Checkpoint** (`feat(dev-signer): key loader (runtime + env)`).

---

## Task 3: BTC `window.unisat` shim

**Files:**
- Create: `web/src/lib/dev-signer/btc-unisat.ts`

Interface to satisfy (from `web/src/stores/bitcoin-wallet-store.ts:21-34`): `requestAccounts`, `getAccounts`, `getPublicKey`, `switchNetwork`, `switchChain`, `signPsbt(psbtHex, {autoFinalized})`, `getNetwork`, `getChain`. The store's `unisat` path (lines 118-147, 306-341) reads the address/pubkey, then `signPsbt(hex,{autoFinalized:true})` and expects a **finalized** PSBT hex back (it extracts the raw tx and broadcasts via esplora).

- [ ] **Step 1: Implement (manual verification, no unit test — integration-tested via E2E)**

```ts
// web/src/lib/dev-signer/btc-unisat.ts
import * as btc from "@scure/btc-signer";
import { hex, base64 } from "@scure/base";
import { WIF } from "@scure/btc-signer";
import { getUnisatChain } from "@/lib/btc-network";
import type { NetworkId } from "@/lib/network-config";

/** Install a window.unisat shim that signs with a WIF key. Idempotent. */
export function installUnisatShim(wif: string, networkId: NetworkId): void {
  const priv = WIF().decode(wif); // Uint8Array
  const pub = btc.utils.pubSchnorr(priv);
  // Taproot key-spend address matches the pool deposit script type used in tests.
  const p2tr = btc.p2tr(pub, undefined, btcNetwork(networkId));

  const shim = {
    async requestAccounts() { return [p2tr.address!]; },
    async getAccounts() { return [p2tr.address!]; },
    async getPublicKey() { return hex.encode(pub); },
    async switchNetwork(_n: string) {},
    async switchChain(_c: string) {},
    async getNetwork() { return "testnet"; },
    async getChain() { return { enum: getUnisatChain(networkId), name: "test", network: "testnet" }; },
    async signPsbt(psbtHex: string, _opts?: { autoFinalized?: boolean }) {
      const tx = btc.Transaction.fromPSBT(hex.decode(psbtHex), { allowUnknownOutputs: true });
      tx.sign(priv);
      tx.finalize();
      return hex.encode(tx.toPSBT());
    },
  };
  (window as unknown as { unisat: typeof shim }).unisat = shim;
}

function btcNetwork(networkId: NetworkId) {
  // regtest/testnet share the testnet param set used elsewhere in the app.
  return networkId.includes("regtest") ? btc.NETWORK : btc.TEST_NETWORK;
}
```

> **Implementer note:** verify the exact `@scure/btc-signer` export names (`WIF`, `p2tr`, `utils.pubSchnorr`, `NETWORK`/`TEST_NETWORK`) against the installed version (`grep \"@scure/btc-signer\" web/package.json`); the store already imports `Transaction` from it, confirming the dep. Match the deposit address type (taproot key-spend) to what `_bind-pool-btc-script.ts` expects.

- [ ] **Step 2: Typecheck** — Run: `cd web && bunx tsc --noEmit` → Expected: no new errors in this file.
- [ ] **Step 3: Checkpoint** (`feat(dev-signer): window.unisat BTC shim`).

---

## Task 4: Sui `window.suiWallet` shim

**Files:**
- Create: `web/src/lib/dev-signer/sui-wallet.ts`

Interface (from `web/src/lib/sui/client.ts:99-145`): `signAndExecuteTransactionBlock({transactionBlock, options})` returning `{ digest, effects:{status:{status,error}} }`. The PTB passed in is an unsigned-kind `Transaction`; the shim sets sender + signs + executes.

- [ ] **Step 1: Implement**

```ts
// web/src/lib/dev-signer/sui-wallet.ts
import { Ed25519Keypair } from "@mysten/sui/keypairs/ed25519";
import { Transaction } from "@mysten/sui/transactions";
import { getSuiClient } from "@/lib/sui/client";
import type { NetworkId } from "@/lib/network-config";

export function installSuiWalletShim(suiSecretKey: string, networkId: NetworkId): void {
  const keypair = Ed25519Keypair.fromSecretKey(suiSecretKey);
  const address = keypair.toSuiAddress();
  const client = getSuiClient(networkId);

  const shim = {
    async signAndExecuteTransactionBlock(input: {
      transactionBlock: unknown;
      options?: { showEffects?: boolean };
    }) {
      const tx = input.transactionBlock as Transaction;
      tx.setSenderIfNotSet(address);
      const result = await client.signAndExecuteTransaction({
        signer: keypair,
        transaction: tx,
        options: { showEffects: true },
      });
      return result as unknown as {
        digest?: string;
        effects?: { status?: { status?: string; error?: string } };
      };
    },
  };
  (window as unknown as { suiWallet: typeof shim }).suiWallet = shim;
}
```

> **Implementer note:** `getSuiClient` is exported from `web/src/lib/sui/client.ts` (confirm the export name; it is used by `getSuiAdapter`). `signAndExecuteTransaction` auto-resolves gas from the signer's coins — the funded dev Sui account must hold SUI for gas. This resolves Section-8 open item "Sui PTB gas handling".

- [ ] **Step 2: Typecheck** — `cd web && bunx tsc --noEmit`.
- [ ] **Step 3: Checkpoint** (`feat(dev-signer): window.suiWallet shim`).

---

## Task 5: `DevSolanaWalletAdapter`

**Files:**
- Create: `web/src/lib/dev-signer/solana-adapter.ts`

Consumer: `shield-flow.tsx:52-53` reads `publicKey` + `sendTransaction` from `useWallet()`. Extending `BaseSignerWalletAdapter` gives `sendTransaction` for free (it calls our `signTransaction` then sends over the connection).

- [ ] **Step 1: Implement**

```ts
// web/src/lib/dev-signer/solana-adapter.ts
import {
  BaseSignerWalletAdapter,
  WalletReadyState,
  type WalletName,
} from "@solana/wallet-adapter-base";
import {
  Keypair,
  PublicKey,
  Transaction,
  VersionedTransaction,
} from "@solana/web3.js";
import bs58 from "bs58";

export const DevWalletName = "UTXOpia Dev Signer" as WalletName<"UTXOpia Dev Signer">;

export class DevSolanaWalletAdapter extends BaseSignerWalletAdapter {
  name = DevWalletName;
  url = "https://utxopia.local/dev";
  icon = "data:image/svg+xml;base64,PHN2Zz48L3N2Zz4="; // 1px empty svg
  readonly supportedTransactionVersions = new Set([0, "legacy"] as const);

  private _keypair: Keypair;
  private _connecting = false;
  private _publicKey: PublicKey | null = null;

  constructor(secretKeyB58: string) {
    super();
    this._keypair = Keypair.fromSecretKey(bs58.decode(secretKeyB58));
  }

  get connecting() { return this._connecting; }
  get publicKey() { return this._publicKey; }
  get readyState() { return WalletReadyState.Installed; }

  async connect(): Promise<void> {
    this._connecting = true;
    this._publicKey = this._keypair.publicKey;
    this._connecting = false;
    this.emit("connect", this._publicKey);
  }

  async disconnect(): Promise<void> {
    this._publicKey = null;
    this.emit("disconnect");
  }

  async signTransaction<T extends Transaction | VersionedTransaction>(tx: T): Promise<T> {
    if (tx instanceof VersionedTransaction) tx.sign([this._keypair]);
    else tx.partialSign(this._keypair);
    return tx;
  }
}
```

> **Implementer note:** `bs58` is already transitively present via wallet-adapter; if `bunx tsc` complains, import from `@solana/web3.js`'s re-export or add `bs58` explicitly. Confirm `WalletReadyState.Installed` so `autoConnect` (providers.tsx:42) picks it up.

- [ ] **Step 2: Typecheck** — `cd web && bunx tsc --noEmit`.
- [ ] **Step 3: Checkpoint** (`feat(dev-signer): DevSolanaWalletAdapter`).

---

## Task 6: Deterministic UTXOpia identity

**Files:**
- Create: `web/src/lib/dev-signer/identity.ts`

Reuses the store action `deriveKeysFromPasskeySeed(seed: Uint8Array)` (`utxopia-store.ts:215,364`) which calls `client.loginWithSeed(seed)` and persists under a `passkey:` id. Feeding it the fixed dev seed yields a deterministic, scannable identity.

- [ ] **Step 1: Implement**

```ts
// web/src/lib/dev-signer/identity.ts
import { hex } from "@scure/base";
import { useUtxopiaStore } from "@/stores/utxopia-store";

/** Seed the UTXOpia privacy identity deterministically from a hex seed. */
export async function loginDevIdentity(seedHex: string): Promise<void> {
  const seed = hex.decode(seedHex.replace(/^0x/, ""));
  await useUtxopiaStore.getState().deriveKeysFromPasskeySeed(seed);
}
```

> **Implementer note:** confirm the store export name (`useUtxopiaStore`) and that `deriveKeysFromPasskeySeed` is exposed on the store state (it is, per `utxopia-store.ts:215`). The seed must be 32 bytes; the ops helper (Task 8) generates it.

- [ ] **Step 2: Typecheck** — `cd web && bunx tsc --noEmit`.
- [ ] **Step 3: Checkpoint** (`feat(dev-signer): deterministic UTXOpia identity`).

---

## Task 7: `<DevSigner/>` mount + providers wiring

**Files:**
- Create: `web/src/lib/dev-signer/DevSigner.tsx`, `web/src/lib/dev-signer/index.ts`
- Modify: `web/src/app/providers.tsx:29-44`

- [ ] **Step 1: Implement the mount component**

```tsx
// web/src/lib/dev-signer/DevSigner.tsx
"use client";
import { useEffect } from "react";
import { detectNetwork } from "@/lib/network-config";
import { isDevSignerEnabled, assertDevSignerSafe } from "./enabled";
import { loadDevKeys } from "./keys";
import { installUnisatShim } from "./btc-unisat";
import { installSuiWalletShim } from "./sui-wallet";
import { loginDevIdentity } from "./identity";

export function DevSigner() {
  useEffect(() => {
    if (!isDevSignerEnabled()) return;
    const network = detectNetwork();
    assertDevSignerSafe(network); // throws on mainnet
    const keys = loadDevKeys();
    if (!keys) {
      console.error("[dev-signer] enabled but no keys provided (window.__UTXOPIA_DEV_KEYS or NEXT_PUBLIC_DEV_*)");
      return;
    }
    console.warn("%c[dev-signer] ACTIVE — throwaway test keys, network=" + network, "color:#fff;background:#b30;padding:2px 6px");
    installUnisatShim(keys.btcWif, network);
    installSuiWalletShim(keys.suiSecretKey, network);
    void loginDevIdentity(keys.utxopiaSeedHex);
  }, []);
  return null;
}
```

- [ ] **Step 2: Implement the barrel**

```ts
// web/src/lib/dev-signer/index.ts
import { isDevSignerEnabled } from "./enabled";
import { loadDevKeys } from "./keys";
import { DevSolanaWalletAdapter } from "./solana-adapter";
export { isDevSignerEnabled } from "./enabled";
export { DevSigner } from "./DevSigner";

/** Wallet-adapter entries to merge into the WalletProvider list (empty unless enabled). */
export function devSolanaAdapters(): DevSolanaWalletAdapter[] {
  if (!isDevSignerEnabled()) return [];
  const keys = loadDevKeys();
  return keys ? [new DevSolanaWalletAdapter(keys.solanaSecretKeyB58)] : [];
}
```

- [ ] **Step 3: Wire into providers.tsx**

Modify the `wallets` memo and render `<DevSigner/>` next to `<StoreHydration/>`:

```tsx
// top of file
import { DevSigner, devSolanaAdapters } from "@/lib/dev-signer";

// replace the wallets memo (was lines 30-37)
const wallets = useMemo(
  () => [new PhantomWalletAdapter(), ...devSolanaAdapters()],
  [],
);

// inside <UiModeProvider>, immediately after <StoreHydration />
<DevSigner />
```

- [ ] **Step 4: Typecheck + dev boot** — Run: `cd web && bunx tsc --noEmit && NEXT_PUBLIC_DEV_SIGNER=0 bun run build` (a normal build with the flag OFF must succeed and tree-shake the dev wallets).
  Expected: build success; `grep -r "UTXOpia Dev Signer" .next` returns nothing meaningful when off (best-effort confirmation of inertness).
- [ ] **Step 5: Checkpoint** (`feat(dev-signer): mount + providers wiring`).

---

## Task 8: Funded-account ops helper

**Files:**
- Create: `ops/scripts/dev-signer-accounts.ts`

Generates (once) and prints the 4 test accounts + addresses to fund, and emits the `window.__UTXOPIA_DEV_KEYS` JSON blob the E2E script injects.

- [ ] **Step 1: Implement**

```ts
// ops/scripts/dev-signer-accounts.ts
// Usage: bun ops/scripts/dev-signer-accounts.ts [generate|show]
import { Keypair } from "@solana/web3.js";
import bs58 from "bs58";
import { Ed25519Keypair } from "@mysten/sui/keypairs/ed25519";
import * as btc from "@scure/btc-signer";
import { hex } from "@scure/base";

const sol = Keypair.generate();
const sui = new Ed25519Keypair();
const btcPriv = crypto.getRandomValues(new Uint8Array(32));
const utxopiaSeed = crypto.getRandomValues(new Uint8Array(32));

const keys = {
  solanaSecretKeyB58: bs58.encode(sol.secretKey),
  suiSecretKey: sui.getSecretKey(),
  btcWif: btc.WIF().encode(btcPriv),
  utxopiaSeedHex: hex.encode(utxopiaSeed),
};

console.log("Fund these addresses, then export the JSON below:\n");
console.log("  Solana:", sol.publicKey.toBase58());
console.log("  Sui:   ", sui.toSuiAddress());
console.log("  BTC:   ", btc.p2tr(btc.utils.pubSchnorr(btcPriv), undefined, btc.TEST_NETWORK).address);
console.log("\nwindow.__UTXOPIA_DEV_KEYS =", JSON.stringify(keys, null, 2));
```

- [ ] **Step 2: Run** — `bun ops/scripts/dev-signer-accounts.ts` → prints 3 addresses + the keys blob.
- [ ] **Step 3: Fund** the printed Solana (devnet airdrop), Sui (testnet faucet), and BTC (regtest mine / testnet faucet) addresses. Document amounts in `web/e2e/README.md`.
- [ ] **Step 4: Checkpoint** (`feat(dev-signer): funded-account ops helper`).

---

## Task 9: agent-browser Phase-A E2E (token loop, both chains)

**Files:**
- Create: `web/e2e/token-loop.e2e.ts`, `web/e2e/README.md`

> Load the runner first: `agent-browser skills get agent-browser` (per the skill, command syntax is served by the CLI — do not guess flags).

- [ ] **Step 1: Write the script outline** (one function per chain; inject keys before first navigation)

```ts
// web/e2e/token-loop.e2e.ts — pseudocode wiring; fill exact agent-browser calls
// after `agent-browser skills get agent-browser`.
// 1. start browser session
// 2. addInitScript: window.__UTXOPIA_DEV_KEYS = <blob from Task 8>
// 3. goto APP_URL with ?network=sui-testnet (then devnet for Solana pass)
// 4. shield: open shield flow, enter amount, click Shield, wait for success toast
// 5. transfer: open send flow, enter stealth recipient + amount, submit, wait success
// 6. unshield: open cash-out, enter address + amount, submit, wait success
// 7. assert each step's success indicator; capture screenshots on failure
```

- [ ] **Step 2: Write README** with: required env (`APP_URL`, `NEXT_PUBLIC_DEV_SIGNER=1`), how to start the app, the Task-8 funding step, and the Phase-B note: "BTC deposit/redeem require the backend stack — run `bun ops/scripts/check-devnet-regtest-infra.ts` first; if it reports red, skip BTC legs."
- [ ] **Step 3: Run Phase A** against a locally running app (`cd web && NEXT_PUBLIC_DEV_SIGNER=1 bun run dev`) for Sui first, then Solana.
  Expected: shield → transfer → unshield all reach success state on each chain.
- [ ] **Step 4: Checkpoint** (`test(dev-signer): phase-A token-loop e2e`).

---

## Task 10: Phase-B BTC legs (gated on infra)

**Files:**
- Modify: `web/e2e/token-loop.e2e.ts` (add `btcDeposit()` + `btcRedeem()` steps behind an `RUN_BTC=1` guard).

- [ ] **Step 1: Add BTC deposit step** — drive the deposit flow; the `window.unisat` shim auto-signs the PSBT and broadcasts via esplora. Wait for the backend deposit-tracker to insert the note (poll the indexer / inbox until the deposited note appears).
- [ ] **Step 2: Add BTC redeem step** — drive cash-out-to-BTC; submit proof to `/api/{sol,sui}/relay?mode=redeem`; poll until the redemption service + Ika produce a BTC txid.
- [ ] **Step 3: Run** — only with `RUN_BTC=1` and a green infra preflight. On both chains.
  Expected: deposit note appears, redeem yields a BTC txid.
- [ ] **Step 4: Checkpoint** (`test(dev-signer): phase-B BTC legs`).

---

## Self-Review

**Spec coverage:** §2 guardrail → Task 1; §3 four shims → Tasks 3–6; §4 key delivery → Task 2 + Task 8; §2 mount/flag → Task 7; §6 E2E (Phase A/B) + guardrail unit test → Tasks 1, 9, 10; §8 open items: Sui gas (Task 4 note), identity-on-mount auto-trigger (Task 7 `DevSigner` `useEffect`), script location `web/e2e/` (Tasks 9–10), mount point (Task 7). All covered.

**Placeholder scan:** Task 9 Step 1 is intentionally an outline because exact `agent-browser` commands must come from `agent-browser skills get agent-browser` at execution time (the skill forbids guessing them) — the surrounding steps and acceptance criteria are concrete. No `TODO`/`TBD` left in production code tasks.

**Type consistency:** `DevKeys` field names (`solanaSecretKeyB58`, `suiSecretKey`, `btcWif`, `utxopiaSeedHex`) are identical across Tasks 2, 7, 8. `isDevSignerEnabled`/`assertDevSignerSafe`/`loadDevKeys`/`devSolanaAdapters`/`DevSigner` names match between definition and use. `installUnisatShim(wif, networkId)` / `installSuiWalletShim(suiSecretKey, networkId)` signatures match their call sites in Task 7.
