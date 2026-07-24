# Circuit CDN — Cloudflare R2 setup (circuit.utxopia.com)

The browser prover fetches circuit artifacts from a CDN. The O2 migration
targets the versioned `https://circuit.utxopia.com/circuits/v2/groth16` release.
The web reads `NEXT_PUBLIC_CIRCUIT_CDN_URL` and sets the base to
the exact `groth16` path when the value already ends in `/groth16`.

## Exact paths the prover requests
```
https://circuit.utxopia.com/circuits/v2/groth16/<variant>/<variant>.zkey
https://circuit.utxopia.com/circuits/v2/groth16/<variant>/<variant>_js/<variant>.wasm
https://circuit.utxopia.com/circuits/v2/groth16/<variant>/<variant>.vkey.json
```
Size: ~14 MB per `.zkey`; 91 variants ≈ 1.3 GB. (R2, not Pages — Pages isn't meant
for GB of large binaries.)

## 1. Stage the files (correct layout)
```
cd circuits
UTXOPIA_CIRCUITS_BUILD_DIR="$PWD/build-o2-v2" \
UTXOPIA_CDN_STAGE_DIR="$PWD/cdn-upload-o2-v2" \
UTXOPIA_CDN_PREFIX="circuits/v2/groth16" \
bash scripts/stage-cdn.sh
# → circuits/cdn-upload-o2-v2/circuits/v2/groth16/<variant>/...
```

## 2. Create the R2 bucket
- Cloudflare dashboard → R2 → Create bucket → name `utxopia-circuits`.
- (Or CLI) `npx wrangler r2 bucket create utxopia-circuits`

## 3. Connect the custom domain
- R2 → `utxopia-circuits` → Settings → **Public access → Custom Domains → Connect Domain** → `circuit.utxopia.com`.
- Because `utxopia.com` is on Cloudflare, it auto-creates the CNAME and provisions TLS. (Do **not** enable the `r2.dev` public URL for production — use the custom domain.)

## 4. CORS (browser fetches cross-origin)
R2 → bucket → Settings → CORS policy:
```json
[{
  "AllowedOrigins": ["https://app.utxopia.com", "https://*.vercel.app", "http://localhost:3000"],
  "AllowedMethods": ["GET", "HEAD"],
  "AllowedHeaders": ["*"],
  "MaxAgeSeconds": 86400
}]
```
(Replace with your real web origins.)

## 5. Upload

Create bucket-scoped S3 credentials in Cloudflare:

1. **Storage & databases → R2 → Overview → Manage API Tokens**.
2. Create an Account or User token with **Object Read & Write**.
3. Scope it to `utxopia-circuits`.
4. Copy the Account ID, Access Key ID, and Secret Access Key. The secret is
   shown only once.

```
export R2_ACCOUNT_ID=...
export R2_ACCESS_KEY_ID=...
export R2_SECRET_ACCESS_KEY=...
export UTXOPIA_CDN_STAGE_DIR="$PWD/cdn-upload-o2-v2"
bash scripts/setup-r2.sh
```
Set content types (rclone usually infers; if not, set per-suffix):
`.wasm → application/wasm`, `.zkey → application/octet-stream`, `.vkey.json → application/json`.

## 6. Enable Cloudflare edge caching
R2 custom domains only cache Cloudflare's default file types unless a Cache Rule
makes every circuit artifact eligible. In particular, `.zkey` can otherwise return
`cf-cache-status: DYNAMIC`.

This is a separate Cloudflare API token from the R2 S3 credentials:

1. **My Profile → API Tokens → Create Token → Custom token**.
2. Add `Zone > Cache Rules > Edit`.
3. Limit Zone Resources to `utxopia.com`.
4. Copy the token once, and copy the Zone ID from the domain Overview page.

Then run:
```
export CLOUDFLARE_API_TOKEN=...
export CLOUDFLARE_ZONE_ID=...
cd circuits
bash scripts/configure-cache-rule.sh
```
The script idempotently adds or updates one rule for
`circuit.utxopia.com/circuits/*`, caches successful responses for one year, and
does not cache error responses. A second verification request should report
`cf-cache-status=HIT`.

## 7. ⚠️ Cache invalidation on re-setup (important)
Filenames are **stable** (`joinsplit_2x2.zkey`) but **content changes** every time
you regenerate the R1CS or trusted setup. The circuit build scripts use Circom
`--O2`; changing from an older O1 build requires new zkeys, vkeys, on-chain
verifier registrations, and CDN artifacts as one coordinated release. With
`immutable` cache headers, a stale old zkey would keep serving. Two options:
- **Purge** the Cloudflare cache for `/circuits/groth16/*` after each re-upload, **or**
- **Version the path** — upload under `/circuits/v2/groth16/...` and set
  `NEXT_PUBLIC_CIRCUIT_CDN_URL` / `circuitCdnUrl` to the exact `groth16` path.
  (Versioning is safer —
  no purge race, and old clients keep working.)

## 8. Point the web at it
Set in the web deploy env (Vercel → Project → Settings → Environment Variables):
```
NEXT_PUBLIC_CIRCUIT_CDN_URL = https://circuit.utxopia.com/circuits/v2/groth16
```
Redeploy. Verify: open `/verify-proof`, pick a circuit — it should load the vkey from
`https://circuit.utxopia.com/circuits/groth16/<variant>/<variant>.vkey.json`.

## Notes
- These are the **dev-ceremony** keys. Re-upload after the real multi-party ceremony before mainnet.
- `range_sum` (disclosure) isn't regenerated — don't upload stale range_sum artifacts as if current.
