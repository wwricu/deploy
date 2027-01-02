VPS deployment repo: deploys Caddy, basic-service and bad-proxy compose config and secrets via GitHub Actions.

## Environment variables

| Env var | Value | Used by |
| --- | --- | --- |
| `API_HOSTNAME` | `api.wwr.icu` (Cloudflare proxied) | Caddy: `/open/*`, `/admin/*`, `/share/*` |
| `DIRECT_HOSTNAME` | `btp.wwr.icu` (Cloudflare DNS-only, points at the VPS) | Caddy: `/bp`, `/btp`, `/h2` proxies; everything else -> `https://{$LIST_DOMAIN}` |
| `RESOURCE_HOSTNAME` | `res.wwr.icu` (CNAME to `api.wwr.icu`) | Caddy: `/image/*` only |
| `LIST_DOMAIN` | `list.wwr.icu` (Cloudflare proxied, OpenList) | reverse-proxy target of `DIRECT_HOSTNAME`'s catch-all |
| `ADMIN_HOSTNAME` | `admin.wwr.icu` (Cloudflare proxied, Vercel `admin-page`) | compose container env; not referenced by the Caddyfile |
| `SSH_HOSTNAME` | VPS address | CI ssh/scp target |
| `USERNAME` | deploy user on VPS (`wwr`) | CI ssh/scp login |
| `PRIVATE_KEY` | SSH private key for `USERNAME` | CI ssh/scp auth |
| `PROXY_SECRET` | 32-hex-digit UUID (dashes optional after substitution) | substituted into `bad_proxy/config.json` as the shared secret for `/bp`, `/btp`, `/h2` |
| `CF_ACCOUNT_ID` | Cloudflare account ID | Cloudflare KV (basic-service config) |
| `CF_API_TOKEN` | Cloudflare API token | Cloudflare KV (basic-service config) |
