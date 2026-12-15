# Self-hosted deployment (gvansh24 fork)

Everything fork-specific lives in `deploy/` and `.github/workflows/deploy-oracle.yml`
on the **`live`** branch, so syncing with upstream never conflicts.

| | |
|---|---|
| URL | http://92.4.88.247:8080/ |
| Host | openclaw OCI instance, `~/server/gods-eye-view` (branch `live`) |
| Container | `gods_eye_view` on docker network `web-gateway`, port 4173 (not published) |
| Gateway | `master_nginx` → `servers/gods-eye-view.conf` in gvansh24/server-infra listens on :8080 |
| Serve mode | `vite build` + `vite preview` (all `/api` providers; no dev key-setup panel) |

## Branches

- `main` — pure mirror of `bilawalsidhu/gods-eye-view`. Update with GitHub's **Sync fork**
  or `git fetch upstream && git push origin upstream/main:main`.
- `live` — `main` + the deploy files. Pushing `live` deploys (GitHub Actions).

Promote upstream changes:

```bash
git fetch upstream
git switch live
git merge upstream/main
git push origin live
```

## First-time server setup

```bash
cd ~/server
git clone -b live https://github.com/gvansh24/gods-eye-view.git
cd gods-eye-view
```

Then push `live` (or re-run the last deploy): the workflow writes `.env` and builds.
GitHub secrets `SERVER_HOST`, `SERVER_USER` and `SSH_PRIVATE_KEY` must exist.

The OCI security list must allow ingress TCP 8080. Host iptables needs no change:
Docker's FORWARD rules handle published ports.

## API keys

Keys live in **GitHub secrets**, not on the server by hand. Every deploy regenerates
the server's `.env` from them, so a hand edit there is overwritten.

```bash
gh secret set CESIUM_ION_TOKEN -R gvansh24/gods-eye-view   # paste when prompted
git commit --allow-empty -m "deploy: pick up new keys" && git push origin live
```

Supported: `CESIUM_ION_TOKEN`, `GOOGLE_MAPS_API_KEY`, `MAPILLARY_CLIENT_TOKEN`,
`AISSTREAM_API_KEY`, `FIRMS_MAP_KEY` (see `deploy/env.example` for what each enables).
To add another, list it in the workflow's `env:`, `envs:` and the `for` loop.
Removing a secret removes the key on the next deploy.

The Cesium, Google and Mapillary tokens are built into the page that every visitor
downloads, so restrict them at the provider to `http://92.4.88.247:8080`.

Changing a secret does nothing until the next push to `live`: the token is baked into
the page at build time. After each deploy the workflow asks Cesium ion whether the
token works from the site's address and prints `CESIUM CHECK` lines; the job fails if
ion refuses it (bad token, Allowed URLs not matching `http://92.4.88.247:8080` exactly,
or an asset not in My Assets). Set `GEV_PUBLIC_URL` in `.env.server` if the address changes.

Non-secret settings (for example the `CCTV_*` switches) go in `~/server/gods-eye-view/.env.server`
on the server; the deploy appends that file to `.env`.

## Why not upstream's Dockerfile

Upstream's root `Dockerfile` and `compose.yaml` run the dev server and trust the
container gateway for Provider Settings, which is only safe on loopback. `deploy/Dockerfile`
serves the production build with `vite preview`, where that panel is not registered.

## Why the gateway headers matter

`servers/gods-eye-view.conf` must send `Host $http_host` (with the port) or the same-site
gate returns 403 on terrain. The forwarding headers make upstream's gate refuse routes
that spend keys (Places, TomTom, OpenAI, Gemini), so those features stay off here. The
deploy workflow's smoke test fails if either behaviour changes.

## Why a separate port

The app hard-codes root paths (`/api/...`, `/models/...`, `/logo.svg`), so it must be
served at `/`. When a domain exists, change `listen`/`server_name` in the gateway's
`servers/gods-eye-view.conf` and add the name to `GEV_ALLOWED_HOSTS` in `.env`.

## Redeploying without a code change

The "Run workflow" button (and `gh workflow run`) does not work in this fork: GitHub only
offers it for workflows on the default branch, and `main` stays a pure upstream mirror.
Push to `live` instead, e.g. `git commit --allow-empty -m "deploy: redeploy" && git push origin live`.
