# Plan — Move Paperclip from Railway to Mac mini (OrbStack + Cloudflare Tunnel)

Status: in progress — stack live, awaiting first admin + Railway import

## Contract
- **Outcome:** Paperclip v2026.916.1 runs always-on on the Mac mini at https://paperclip.vibesoccer26.com, single-user, Railway retired.
- **Constraints:** existing OrbStack + dashboard-managed tunnel `secondbrain` (cloudflared runs as a container, routes by container name); no router ports; no host ports; other services (n8n, karakeep) untouched.
- **Non-goals:** multi-user/public signups, CI auto-deploy to the Mac mini, changing other apps' Access setup.
- **Acceptance:** health OK through the tunnel; Access "Owner only" in front; survives reboot; imported company complete; one local-agent task succeeds; Railway stopped.

## Decisions
- Container on OrbStack (matches existing ops; image bundles Claude/Codex/OpenCode/Gemini/Kimi CLIs).
- Prebuilt upstream image `ghcr.io/paperclipai/paperclip:2026.916.1` (arm64 verified on GHCR). Fork has no functional diff.
- Postgres 17 container (internal network only).
- `authenticated` + `public` exposure, loopback-free: reachable only via the cloudflared edge network.

## Phases
| # | Phase | Owner | Status |
|---|---|---|---|
| 1 | Discover cloudflared network, fill `.env` | Claude (SSH) | done — `secondbrain` |
| 2 | `docker compose up`, in-container health | Claude (SSH) | done |
| 3 | Tunnel route + Access app | Claude via Chrome | done — 302 to Access verified |
| 4 | First admin via bootstrap-ceo | Claude mints, user accepts | invite minted |
| 5 | Export Railway → import, verify, agent smoke task | user + Claude | todo |
| 6 | Always-on host settings + backups, reboot test | user | todo |
| 7 | Stop Railway | user | todo |

Execution detail: [runbook.md](runbook.md). Files: [compose.yml](compose.yml), [.env.example](.env.example).

## Risks
- Secrets encrypted by Railway's key may not import → re-enter.
- `bootstrap-ceo` needs a throwaway --config (see runbook step 5).
- OrbStack needs a logged-in session → auto-login required for unattended restarts.
- Losing the `paperclip-data` volume loses the secrets master key → back it up.

## Unresolved
- none
