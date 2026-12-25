# My Fleet Manager

A white-label booking, payments and operations platform for rental &amp; hire businesses.
By **BRXSolutions**.

```
index.html        Home / landing page
admin/            The admin console (the engine)
booking/ pay/     Public booking and payment pages
agreement/ forms/ Agreements and customer forms
agents/ grooming/ embed/   Agent portal, groomer portal, embeddable widget
workflows/        n8n backend workflows (import into your own n8n)
docs/             Knowledge base, data-table schemas, GHL field map
docker-compose.yml + .env.example   Run n8n locally in one command
SETUP.md          Step-by-step setup
```

## Quick start
1. `cp .env.example .env`, fill in your values.
2. `docker compose up -d` (n8n at http://localhost:5678).
3. Import the workflows, reconnect credentials, recreate the data tables (see SETUP.md).
4. Open `admin/`, set your backend in ⚙ Settings, sign in.

## Hosting
The front end is static — host it on GitHub Pages. The back end is n8n — local to start,
or a free Oracle Cloud VM / cheap droplet to go always-on. See SETUP.md.

Contains no customer data and no live secrets. Set your own in `.env`.
