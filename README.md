# tushardev.com

Personal brand landing page for Tushar Verma. Static single-page site (`index.html`), no build step.

## Local development

```bash
powershell -ExecutionPolicy Bypass -File serve.ps1
```

Then open `http://localhost:8934`.

## Deploying to the VM

The site is served on the VM by Caddy, alongside other services (`collector-hl`, `trades-hl`) managed by the swinglab repo's `docker-compose.yml`. Caddy reads static files from `site/tushardev/` (mounted read-only as `/srv-public`).

On the VM, in the swinglab repo path (`VM_REPO_PATH`):

```bash
git clone https://github.com/0xUptimeTV/front-page.git /tmp/front-page-deploy
rm -rf $VM_REPO_PATH/site/tushardev/*
cp /tmp/front-page-deploy/index.html $VM_REPO_PATH/site/tushardev/
```

Then redeploy only the web service, surgically:

```bash
cd $VM_REPO_PATH
docker compose up -d --no-deps web
docker compose ps
```

`docker compose ps` should show `collector-hl` and `trades-hl` at their prior uptime, untouched. Then verify `https://tushardev.com` loads externally.

**Never run `docker compose up` without `--no-deps` here** — it would restart the trading containers too.
