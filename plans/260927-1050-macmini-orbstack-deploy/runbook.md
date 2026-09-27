# Runbook — Paperclip on Mac mini (OrbStack) via Cloudflare Tunnel

Run on the Mac mini unless noted. Stop at any failed check.

## 0. Get the files onto the Mac mini
```sh
git clone https://github.com/thi3f2605/paperclip.git ~/paperclip-src   # or git pull if already cloned
mkdir -p ~/services/paperclip
cp ~/paperclip-src/plans/260927-1050-macmini-orbstack-deploy/{compose.yml,.env.example} ~/services/paperclip/
cd ~/services/paperclip && cp .env.example .env
```

## 1. Find the cloudflared network + check for collisions
```sh
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Networks}}'
```
- Copy the network name shown for the cloudflared container into `.env` → `EDGE_NETWORK=`.
- Confirm no existing container is named `paperclip` or `paperclip-db`.

## 2. Fill secrets
```sh
for k in POSTGRES_PASSWORD BETTER_AUTH_SECRET PAPERCLIP_TOOL_ACTION_SIGNING_SECRET; do
  sed -i '' "s|^$k=.*|$k=$(openssl rand -hex 32)|" .env
done
chmod 600 .env
```

## 3. Start
```sh
docker compose pull
docker compose up -d
docker compose logs -f paperclip     # wait for "listening"; first boot runs migrations
docker exec paperclip curl -fsS http://localhost:3100/api/health
```

## 4. Cloudflare (dashboard; Claude can do this in Chrome with your OK)
1. Networking → Tunnels → `secondbrain` → Routes → Add route → Published application:
   `paperclip.vibesoccer26.com` → `http://paperclip:3100`
2. Zero Trust → Access controls → Applications → Create → Self-hosted:
   domain `paperclip.vibesoccer26.com`, policy **Owner only** (reuse existing).

Check from a phone on mobile data: Access login appears, then Paperclip.

## 5. First admin (public mode has no browser claim)
The CLI refuses to run without a config file (the server here is env-configured),
so feed it a throwaway config in /tmp — never write one under /paperclip.
Run as `node` with a /tmp HOME so npx caches don't land root-owned in the volume:
```sh
printf '%s' '{"$meta":{"version":1,"updatedAt":"2026-09-27T00:00:00Z","source":"configure"},"database":{"mode":"postgres"},"logging":{"mode":"file","logDir":"/tmp/bh/logs"},"server":{"deploymentMode":"authenticated","exposure":"public","host":"0.0.0.0","port":3100},"auth":{"baseUrlMode":"explicit","publicBaseUrl":"https://paperclip.vibesoccer26.com"}}' \
  | docker exec -i -u node paperclip sh -c 'mkdir -p /tmp/bh && cat > /tmp/bh/config.json'
# Output goes to a file inside the container: piping npx straight back over
# ssh can hang after the invite is minted and lose the one-time URL.
docker exec -u node -e HOME=/tmp/bh-home paperclip bash -c \
  'npx --yes paperclipai@2026.916.1 auth bootstrap-ceo --config /tmp/bh/config.json \
     --base-url https://paperclip.vibesoccer26.com > /tmp/bh/out.txt 2>&1 </dev/null;
   grep -E "Invite URL|Expires" /tmp/bh/out.txt; rm -rf /tmp/bh'
```
`DATABASE_URL` is inherited from the container env. Open the printed invite URL
(valid 72h), pass Access, then sign up — the account that accepts it becomes admin.
Add `--force` to mint a replacement if the invite expired.

## 6. Migrate from Railway
1. Railway instance → Company settings → Export (full bundle). Download it.
2. Mac mini instance → Import the bundle. Verify agents, projects, tasks, routines.
3. Re-enter company secrets / provider sign-ins if the import reports them missing
   (secret values are encrypted with Railway's master key).
4. Run one task with a Claude or Codex agent end to end.
5. Only then: stop the Railway service (keep it paused a few days before deleting).

## 7. Always-on host
- macOS Settings → Energy: prevent sleep; "Start up automatically after a power failure".
- OrbStack → Settings: start at login. Enable macOS auto-login for the service user
  (OrbStack only runs inside a logged-in session).
- Reboot once and re-run the health check from step 3.

## 8. Backups (weekly minimum)
```sh
docker exec paperclip-db pg_dump -U paperclip paperclip | gzip > ~/backups/paperclip-$(date +%F).sql.gz
docker run --rm -v paperclip_paperclip-data:/d -v ~/backups:/b alpine \
  tar czf /b/paperclip-data-$(date +%F).tgz -C /d .
```
The data volume holds the secrets master key — without it, stored secrets are unrecoverable.

## Update / rollback
Change `PAPERCLIP_VERSION` in `.env`, back up (step 8), `docker compose pull && docker compose up -d`.
Rollback = previous tag + restore the DB dump taken before the upgrade (migrations are forward-only).
