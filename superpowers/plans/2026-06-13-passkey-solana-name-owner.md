# Passkey → Solana Name-Owner Key Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let passkey-only users self-own a `.utxopia.sol` receive name by deriving a dedicated Solana keypair from their existing passkey seed — no Privy, no relayer-owned domains, no change to their fund-controlling ZK keys.

**Architecture:** A new derivation utility turns the 32-byte passkey seed into a name-owner Solana keypair via HKDF domain-separation (`@noble/hashes`) + `Keypair.fromSeed` (`@solana/web3.js`) — both audited, both already deps. The keypair is held in memory after passkey login and exposed as a third "authority" alongside wallet/Privy in `use-sns-name`. The relayer still sponsors gas; the user signs the SNS register tx with the derived key, so they **own** the name and only they can repoint it.

**Tech Stack:** TypeScript, React, `@noble/hashes` (HKDF/SHA-256, audited), `@solana/web3.js` (`Keypair.fromSeed`), `@solana/wallet-adapter-react`.

**Security invariants (do not violate):**
- The derived key is **domain-separated** from the ZK fund keys via a distinct, frozen HKDF label `"utxopia:solana-name-owner:v1"`. It must NOT reuse the passkey seed directly or any ZK-key label.
- Use only audited `@noble` / `web3.js` calls — no hand-rolled crypto.
- The derived key holds **no funds**; it is only a name-owner identity. Keep it in memory only (never persisted in plaintext) — same lifetime as the in-memory ZK keys.
- Ship a committed **test vector** (fixed seed → fixed pubkey) so the derivation can never silently change (changing it would orphan registered names).

---

## File Structure

- **Create** `web/src/lib/names/passkey-solana-key.ts` — pure derivation: `deriveNameOwnerKeypair(seed) → Keypair`. One responsibility, no React.
- **Create** `web/src/lib/names/passkey-solana-key.test.ts` — derivation determinism + test vector + domain-separation check.
- **Modify** `web/src/stores/utxopia-store.ts` — at `deriveKeysFromPasskeySeed`, also derive + hold the name-owner keypair in memory; expose `passkeyNameOwner` (pubkey + raw secret for signing) + a clear-on-logout.
- **Create** `web/src/hooks/use-passkey-solana-authority.tsx` — small hook returning `{ publicKey, signTransaction, enabled }` from the store's in-memory keypair.
- **Modify** `web/src/hooks/use-sns-name.tsx` — add the passkey authority to `activeAuthority`, `canRegister`, and `signAndSubmitSnsTransaction`.

---

## Task 1: Pure name-owner key derivation + test vector

**Files:**
- Create: `web/src/lib/names/passkey-solana-key.ts`
- Test: `web/src/lib/names/passkey-solana-key.test.ts`

- [ ] **Step 1: Write the failing test (determinism + fixed vector + domain separation)**

```ts
// web/src/lib/names/passkey-solana-key.test.ts
import { describe, it, expect } from "bun:test";
import { Keypair } from "@solana/web3.js";
import { deriveNameOwnerKeypair, NAME_OWNER_HKDF_LABEL } from "./passkey-solana-key";

const SEED = new Uint8Array(32).fill(7); // fixed test seed

describe("deriveNameOwnerKeypair", () => {
  it("is deterministic for the same seed", () => {
    const a = deriveNameOwnerKeypair(SEED);
    const b = deriveNameOwnerKeypair(SEED);
    expect(a.publicKey.toBase58()).toBe(b.publicKey.toBase58());
  });

  it("is a valid Solana keypair", () => {
    const kp = deriveNameOwnerKeypair(SEED);
    expect(kp).toBeInstanceOf(Keypair);
    expect(kp.publicKey.toBytes()).toHaveLength(32);
  });

  it("is domain-separated from the raw seed (not Keypair.fromSeed(seed))", () => {
    const derived = deriveNameOwnerKeypair(SEED).publicKey.toBase58();
    const naive = Keypair.fromSeed(SEED).publicKey.toBase58();
    expect(derived).not.toBe(naive);
  });

  it("uses the frozen v1 label", () => {
    expect(NAME_OWNER_HKDF_LABEL).toBe("utxopia:solana-name-owner:v1");
  });

  // FROZEN TEST VECTOR — if this fails, the derivation changed and would orphan
  // every registered name. Do NOT update it without a deliberate v2 migration.
  it("matches the frozen test vector", () => {
    expect(deriveNameOwnerKeypair(SEED).publicKey.toBase58()).toBe(
      "__FILL_FROM_FIRST_GREEN_RUN__",
    );
  });
});
```

- [ ] **Step 2: Run it — expect failure (module not found)**

Run: `cd web && bun test src/lib/names/passkey-solana-key.test.ts`
Expected: FAIL — `Cannot find module './passkey-solana-key'`.

- [ ] **Step 3: Implement the derivation (audited primitives only)**

```ts
// web/src/lib/names/passkey-solana-key.ts
import { hkdf } from "@noble/hashes/hkdf";
import { sha256 } from "@noble/hashes/sha2";
import { Keypair } from "@solana/web3.js";

/** FROZEN domain separator. Distinct from any ZK-key label so the name-owner key
 *  is cryptographically independent from the fund-controlling keys. A change
 *  re-derives every name owner and orphans registered names — bump to v2 only as
 *  a deliberate, migrated break. */
export const NAME_OWNER_HKDF_LABEL = "utxopia:solana-name-owner:v1";

/** Derive a dedicated, non-fund Solana keypair from the 32-byte passkey seed.
 *  HKDF-SHA256 (RFC 5869) for domain separation + ed25519 seed→keypair
 *  (Keypair.fromSeed). No custom crypto. */
export function deriveNameOwnerKeypair(passkeySeed: Uint8Array): Keypair {
  if (passkeySeed.length !== 32) {
    throw new Error("passkey seed must be 32 bytes");
  }
  // ikm = passkey seed; salt = empty (the seed is already high-entropy);
  // info = frozen label; 32-byte output = ed25519 seed.
  const ed25519Seed = hkdf(
    sha256,
    passkeySeed,
    new Uint8Array(0),
    new TextEncoder().encode(NAME_OWNER_HKDF_LABEL),
    32,
  );
  return Keypair.fromSeed(ed25519Seed);
}
```

- [ ] **Step 4: Run — first green run prints the vector; paste it into the test**

Run: `cd web && bun test src/lib/names/passkey-solana-key.test.ts`
Expected: 4 pass, 1 fail (the frozen-vector test, still `__FILL...__`). Read the
actual `publicKey.toBase58()` from the determinism test (add a temporary
`console.log(deriveNameOwnerKeypair(SEED).publicKey.toBase58())` if needed),
paste it into `__FILL_FROM_FIRST_GREEN_RUN__`, remove the temp log.

- [ ] **Step 5: Run — all green**

Run: `cd web && bun test src/lib/names/passkey-solana-key.test.ts`
Expected: 5 passed.

- [ ] **Step 6: Commit**

```bash
cd web && git add src/lib/names/passkey-solana-key.ts src/lib/names/passkey-solana-key.test.ts
git commit -m "feat(names): derive name-owner Solana key from passkey seed (audited HKDF + fromSeed)"
```

---

## Task 2: Hold the name-owner keypair in memory at passkey login

**Files:**
- Modify: `web/src/stores/utxopia-store.ts` (the `deriveKeysFromPasskeySeed` action, ~line 358–371; the store state type ~line 199–211; the logout/clear action)

- [ ] **Step 1: Add in-memory state + derivation at login**

In `utxopia-store.ts`, add to the store state type a field:
```ts
  /** In-memory name-owner Solana keypair derived from the passkey seed.
   *  Non-fund; used only to own + sign the user's .utxopia.sol name. Never
   *  persisted. null for wallet/Privy logins (they bring their own authority). */
  passkeyNameOwnerSecret: Uint8Array | null;
```
Initialize it to `null` in the store's initial state.

In `deriveKeysFromPasskeySeed`, after `await client.loginWithSeed(seed)` and the
existing persistence, derive and stash the keypair secret:
```ts
import { deriveNameOwnerKeypair } from "@/lib/names/passkey-solana-key";
// ...inside deriveKeysFromPasskeySeed(seed), after loginWithSeed:
const nameOwner = deriveNameOwnerKeypair(seed);
set({ passkeyNameOwnerSecret: nameOwner.secretKey });
```

- [ ] **Step 2: Clear it on logout**

In the existing `clearKeys` / logout action, add:
```ts
    set({ passkeyNameOwnerSecret: null });
```

- [ ] **Step 3: Typecheck**

Run: `cd web && npx tsc --noEmit -p tsconfig.json 2>&1 | grep utxopia-store`
Expected: no output (no type errors in the file).

- [ ] **Step 4: Commit**

```bash
cd web && git add src/stores/utxopia-store.ts
git commit -m "feat(names): hold passkey-derived name-owner key in memory after login"
```

---

## Task 3: Expose a passkey Solana authority hook

**Files:**
- Create: `web/src/hooks/use-passkey-solana-authority.tsx`

- [ ] **Step 1: Implement the hook**

```tsx
// web/src/hooks/use-passkey-solana-authority.tsx
"use client";

import { useMemo } from "react";
import { Keypair, PublicKey, Transaction } from "@solana/web3.js";
import { useUtxopiaStore } from "@/stores/utxopia-store";

export interface PasskeySolanaAuthority {
  enabled: boolean;
  publicKey: PublicKey | null;
  signTransaction: (tx: Transaction) => Promise<Transaction>;
}

/** Surfaces the in-memory passkey-derived name-owner key as a Solana signer,
 *  so passkey users can own + sign their .utxopia.sol name. No funds live here. */
export function usePasskeySolanaAuthority(): PasskeySolanaAuthority {
  const secret = useUtxopiaStore((s) => s.passkeyNameOwnerSecret);

  return useMemo(() => {
    if (!secret) {
      return {
        enabled: false,
        publicKey: null,
        signTransaction: async () => {
          throw new Error("No passkey name-owner key in memory");
        },
      };
    }
    const kp = Keypair.fromSecretKey(secret);
    return {
      enabled: true,
      publicKey: kp.publicKey,
      signTransaction: async (tx: Transaction) => {
        tx.partialSign(kp);
        return tx;
      },
    };
  }, [secret]);
}
```

- [ ] **Step 2: Typecheck**

Run: `cd web && npx tsc --noEmit -p tsconfig.json 2>&1 | grep use-passkey-solana-authority`
Expected: no output.

- [ ] **Step 3: Commit**

```bash
cd web && git add src/hooks/use-passkey-solana-authority.tsx
git commit -m "feat(names): usePasskeySolanaAuthority hook (in-memory name-owner signer)"
```

---

## Task 4: Wire the passkey authority into SNS registration

**Files:**
- Modify: `web/src/hooks/use-sns-name.tsx` (authorities ~line 88–101; `signAndSubmitSnsTransaction` ~line 104–114; owner selection ~line 278)

- [ ] **Step 1: Import + build the passkey authority**

Near the other authority hooks (`const privySolana = usePrivySolanaAuthority();`), add:
```ts
import { usePasskeySolanaAuthority } from "@/hooks/use-passkey-solana-authority";
// ...inside the hook body:
const passkeySolana = usePasskeySolanaAuthority();
const passkeyAuthority = useMemo(
  () => passkeySolana.publicKey
    ? { publicKey: passkeySolana.publicKey, label: "passkey" as const }
    : null,
  [passkeySolana.publicKey],
);
```

- [ ] **Step 2: Add it to the fallback chain + canRegister**

Change:
```ts
const activeAuthority = walletAuthority ?? privyAuthority;
const canRegister = Boolean(walletAuthority || privySolana.enabled);
```
to:
```ts
const activeAuthority = walletAuthority ?? privyAuthority ?? passkeyAuthority;
const canRegister = Boolean(walletAuthority || privySolana.enabled || passkeySolana.enabled);
```
Also widen the `authorityLabel` type (line ~61) from `"wallet" | "privy" | null`
to `"wallet" | "privy" | "passkey" | null`.

- [ ] **Step 3: Teach the signer to use the passkey key**

In `signAndSubmitSnsTransaction`, add a branch before the throw:
```ts
    if (passkeySolana.publicKey?.equals(signer)) {
      return passkeySolana.signTransaction(tx);
    }
```
and add `passkeySolana` to its `useCallback` deps array.

- [ ] **Step 4: Use the passkey pubkey as owner when it's the active authority**

At the owner-selection site (~line 278):
```ts
const owner = walletAuthority?.publicKey
  ?? passkeyAuthority?.publicKey
  ?? await privySolana.ensureWallet();
```
(passkey before the Privy `ensureWallet()` so passkey users don't get prompted to
create a Privy wallet.)

- [ ] **Step 5: Typecheck + lint**

Run: `cd web && npx tsc --noEmit -p tsconfig.json 2>&1 | grep use-sns-name; npx eslint src/hooks/use-sns-name.tsx`
Expected: no output (clean).

- [ ] **Step 6: Commit**

```bash
cd web && git add src/hooks/use-sns-name.tsx
git commit -m "feat(names): passkey users can own + register .utxopia.sol names"
```

---

## Task 5: End-to-end verification (manual, on a passkey account)

**Files:** none (verification only)

- [ ] **Step 1: Build passes**

Run: `cd web && npx next build --webpack 2>&1 | tail -5`
Expected: build completes with no type/lint errors.

- [ ] **Step 2: Manual flow (local dev or deployed)**

1. Log in with a **passkey-only** account (no external wallet, no Privy).
2. On the vault, the **first-login name prompt** (`ReceiveNamePrompt`) should now
   appear — `canRegister` is true via the passkey authority.
3. Type a name → Register. Assert: the SNS register tx is signed by the
   passkey-derived key, the relayer sponsors the fee, and `sns.hasRegisteredSnsName`
   flips true (the prompt closes).
4. Reload → the same name resolves (the owner is the deterministic passkey-derived
   key, so it re-derives identically).
5. In Settings → Receive name, confirm it shows the registered name (no longer
   "Wallet required").

- [ ] **Step 3: Note any relayer fee-ATA gap**

The relayer prepares the register tx with `feeSource = ATA(mint, owner)`
(`/api/sns/register/route.ts:213`). A brand-new passkey-owner has no ATA; confirm
the register route creates/funds it (it already does for wallet/Privy owners). If
registration fails on a missing fee ATA, that's the fix site — not the derivation.

---

## Self-review notes
- **Spec coverage:** derivation (T1) · in-memory hold (T2) · signer hook (T3) ·
  registration wiring (T4) · E2E (T5). All requirements covered.
- **Security:** audited primitives only; frozen domain label + committed test
  vector; in-memory non-fund key; domain-separated from ZK keys. Run
  `/security-review` on the T1–T4 diff before merge.
- **Type consistency:** `passkeyNameOwnerSecret: Uint8Array | null` (store) →
  `usePasskeySolanaAuthority(): { enabled, publicKey, signTransaction }` →
  `passkeyAuthority { publicKey, label: "passkey" }` (use-sns-name). Consistent.
