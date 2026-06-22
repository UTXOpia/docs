# Google login + passkey vault key

Date: 2026-06-22
Status: approved → implemented

## Problem
zkLogin (Google) authenticates a Sui address but exposes no stable user-held
secret (ephemeral keys rotate each session), so it cannot unlock the private
shielded vault — it is receive-only today. Users want easy Google onboarding
*and* the ability to spend.

## Decisions (approved)
1. **Canonical identity = Google.** The Google zkLogin address is the account:
   it owns the SuiNS name, receives public funds, and signs its own Sui txs.
2. **Vault key = pure passkey.** The private vault (spending/nullifying/viewing
   keys + the stealth-meta shielded-receive identity) is derived purely from the
   passkey PRF seed, chain-scoped, exactly as the existing passkey path. It is
   Google-independent (same passkey → same vault under any account).
3. **Prompt timing = proactive.** Right after Google login, prompt to add/use a
   passkey to unlock spending. Dismissible → stays receive-only.

zkLogin CAN sign messages/txs (used for the account), but its signatures are not
deterministic, so they are never used to derive vault keys. The only stable
zkLogin value is the server salt, which is not user-held → not used (self-custody).

## Identity model
- Account / public address / SuiNS name ownership → Google zkLogin address.
- Private vault keys + stealth-meta → passkey PRF seed.
- A SuiNS name owned by the Google address publishes the passkey-derived stealth
  meta in its content hash, so others can send shielded funds.

The plumbing already supports this: `consumeSuiZkLoginCallback` persists the
Google address via `saveSuiAuthState({method:"zklogin"})`; `deriveKeysFromPasskeySeed`
sets vault keys without touching the account address; `suiAccount = suiAuth?.address
?? passkeySuiAddress` so the Google address wins when present.

## Flows
- **New Google sign-up:** Google callback sets address (vault locked) → proactive
  "Add a passkey to unlock spending" → passkey PRF → vault unlocked. Dismiss → receive-only.
- **Returning Google user:** if this browser has a stored credential, the passkey
  CTA reads "Sign in with passkey" (unlock); else "Create passkey". A
  "use an existing passkey" link forces the authenticate path for cross-device
  (synced passkey reproduces the same vault).
- **Passkey-only / wallet logins:** unchanged.

## Components
- `sui-auth-panel.tsx`: `accountMethod` state (zklogin/wallet) set on
  callback/wallet-connect/mount; `vaultUnlocked` + `googleReceiveOnly` derived;
  proactive banner; `unlockWithPasskey(forceAuthenticate)` (usePasskeyLogin
  delegates with false; the cross-device link calls true).
- No store changes (vault stays pure-passkey). No separate link-record file —
  `hasPasskeyCredential` drives wording; the force-authenticate link covers cross-device (YAGNI).

## Edge cases
- Passkey dismissed → receive-only; spend/claim gated on `stealthAddressEncoded`.
- No PRF authenticator → existing random-seed-in-localStorage fallback (device-bound).
- Biometric cancel → no error, stays receive-only.
- Same passkey under a different Google account → same vault (Decision B), expected.

## Testing
- Type-check (done). Manual/dev-signer: Google → add passkey → vault unlocks →
  claim name (owned by Google address, passkey stealth meta) → send. Returning
  login shows unlock. Dismiss path stays receive-only.
