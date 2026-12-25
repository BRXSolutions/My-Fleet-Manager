# My Fleet Manager — Setup

Stand up the engine on your own n8n. Start local (free), go public when ready.

## 1. Run n8n (local, free)

With Docker + the included compose file:

```bash
cp .env.example .env     # then edit .env with your values
docker compose up -d
```

n8n is now at **http://localhost:5678**. Data persists in the `n8n_data` volume.

(No Docker? `npx n8n` also works and stores data in `~/.n8n`.)

## 2. Set your engine config

Edit `.env`:
- `ENGINE_TSECRET` — a long random string (signs every login token). Generate one, keep it private.
- `ENGINE_LOCATION_ID` — your GoHighLevel location id.
- `ENGINE_SHARED_PASSCODE` — a shared admin passcode, or blank for per-user only.

These are exposed to the Code nodes as `$env.ENGINE_TSECRET`, etc. In the imported
workflows, replace the placeholders (`REDACTED_TSECRET`, `YOUR_LOCATION_ID`,
`CHANGE_ME_SHARED_PASSCODE`) with `$env.ENGINE_TSECRET` / `$env.ENGINE_LOCATION_ID` /
`$env.ENGINE_SHARED_PASSCODE`, or just paste your real values in. Do the same for
`YOUR-N8N-HOST` where workflows call each other (use your own host).

## 3. Create credentials in n8n

Settings → Credentials. Add the ones the workflows use:
- GoHighLevel (Private Integration Token, as a Header Auth credential)
- Gmail (OAuth2)
- RCM (if you still use it)
- Slack
Then open each imported workflow and pick your credential on the nodes that need one
(they were exported with credentials removed).

## 4. Recreate the data tables

The engine uses n8n data tables. Recreate them from `docs/datatable-schemas.md`
(table names + columns). Same for your GHL custom fields — see `docs/ghl-field-map.md`.

## 5. Import the workflows

Workflows → Import from File. Start with:
`Admin_API_Login`, `Admin_API_Bookings`, `Admin_API_Payments`, then the rest in `workflows/`.

## 6. Connect the admin app

Open `admin/index.html`, click **⚙ Backend settings**, set the n8n base to
`http://localhost:5678/webhook` (or your public URL), save, and sign in.

## Going public (always-on)

- **Oracle Cloud Free Tier** — launch an Always Free Ampere (ARM) Ubuntu VM, install Docker,
  run the same compose file, and put **Cloudflare Tunnel** in front for a free HTTPS URL.
- **Hetzner / DigitalOcean** — a ~€4–6/mo droplet, Docker, a domain + HTTPS (Caddy).

Set `N8N_HOST`, `N8N_PROTOCOL=https` and `WEBHOOK_URL=https://your-domain/` in `.env`
so webhooks resolve correctly. Outside services (GHL, Stripe) can only call a public URL,
so a public host is needed once you go live.
