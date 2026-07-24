# Circuit CDN — Cloudflare R2 setup (circuit.utxopia.com)

The browser prover fetches circuit artifacts from a CDN. Config now points at
`https://circuit.utxopia.com` (`sdk/config.ts` devnet+mainnet `circuitCdnUrl`).
The web reads `NEXT_PUBLIC_CIRCUIT_CDN_URL` and sets the base to
`{cdn}/circuits/groth16` (`web/src/hooks/use-prover.tsx`).

## Exact paths the prover requests
```
https://circuit.utxopia.com/circuits/groth16/<variant>/<variant>.zkey
https://circuit.utxopia.com/circuits/groth16/<variant>/<variant>_js/<variant>.wasm
https://circuit.utxopia.com/circuits/groth16/<variant>/<variant>.vkey.json
```
Size: ~14 MB per `.zkey`; 91 variants ≈ 1.3 GB. (R2, not Pages — Pages isn't meant
for GB of large binaries.)

## 1. Stage the files (correct layout)
```
cd circuits && bash scripts/stage-cdn.sh
# → circuits/cdn-upload/circuits/groth16/<variant>/...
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
```
# rclone remote "r2" configured for Cloudflare R2 (S3 API, account + R2 tokens)
rclone sync circuits/cdn-upload/ r2:utxopia-circuits/ --progress \
  --header-upload "Cache-Control: public, max-age=31536000, immutable"
```
Set content types (rclone usually infers; if not, set per-suffix):
`.wasm → application/wasm`, `.zkey → application/octet-stream`, `.vkey.json → application/json`.

## 6. Enable Cloudflare edge caching
R2 custom domains only cache Cloudflare's default file types unless a Cache Rule
makes every circuit artifact eligible. In particular, `.zkey` can otherwise return
`cf-cache-status: DYNAMIC`.

Create an API token with `Zone > Cache Rules > Edit`, then run:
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
- **Version the path** — upload under `/circuits/v2/groth16/...` and bump
  `NEXT_PUBLIC_CIRCUIT_CDN_URL` / `circuitCdnUrl` accordingly. (Versioning is safer —
  no purge race, and old clients keep working.)

## 8. Point the web at it
Set in the web deploy env (Vercel → Project → Settings → Environment Variables):
```
NEXT_PUBLIC_CIRCUIT_CDN_URL = https://circuit.utxopia.com
```
Redeploy. Verify: open `/verify-proof`, pick a circuit — it should load the vkey from
`https://circuit.utxopia.com/circuits/groth16/<variant>/<variant>.vkey.json`.

## Notes
- These are the **dev-ceremony** keys. Re-upload after the real multi-party ceremony before mainnet.
- `range_sum` (disclosure) isn't regenerated — don't upload stale range_sum artifacts as if current.
