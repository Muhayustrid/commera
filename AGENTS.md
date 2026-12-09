# Commera — Roti Ropi fork

Independent fork of [bwhtech/commera](https://github.com/bwhtech/commera): the open-source
storefront and merchant dashboard for ERPNext. Licence: AGPL-3.0.

- `origin` = https://github.com/Muhayustrid/commera (branch `develop`)
- `upstream` = https://github.com/bwhtech/commera (branch `develop`)
- This is an app inside a bench, but the live sites are Docker stacks in the parent repo
  `../../../..` (ERPNext-Project). Read the parent `AGENTS.md` before any Docker or site
  operation: `../../../../AGENTS.md`.

## Where the app runs

| | dev | prod |
|---|---|---|
| URL | http://dev.localhost:8000 | http://erp.localhost:8090 |
| site | `dev.localhost` | `erp.localhost` |
| Frappe / ERPNext | 16.61.0 / 16.61.0 | 16.52.0 / 16.51.1 |
| installed | `builder` 1.40.1, `commera` 1.0.0 | same |

- Merchant dashboard: `/commera` (login required). Storefront: `/products`.
- `/products` returns 503 "We're getting the store ready" until a Commera Market, theme and
  settings are configured and published. That is intentional; check `/commera` for the real state.
- Image runtime: Python 3.14, Node 24. The host's local bench may differ; the Docker images are the
  target.
- Both sites hold restored production data. Treat every write as a production write. Back up
  before a prod rebuild from the parent: `docker/erp backup prod`.
- Site credentials: `docker/erp password dev|prod` in the parent. Never commit them.

## How code reaches a site

The parent image build copies this working tree (not a git clone) into
`/home/frappe/frappe-bench/apps/commera`, installs its Python deps, and runs
`bench build --production`, which runs this app's `yarn build` (dashboard, builder plugin,
tailwind). The generated `commera/public/commera/`, `commera/public/builder_plugins/`,
`commera/public/core_plugins/` and `commera/www/commera.html` are gitignored and only exist inside
the image (or on the host after a local build).

A source change therefore reaches a site only after a rebuild, from the parent:

```bash
cd ../../../..
docker/erp rebuild dev          # ~20 min: image + recreate + bootstrap migrate
docker/erp backup prod
docker/erp rebuild prod
```

`bootstrap.sh` installs every app listed in `SITE_APPS` (parent `.env.dev` / `.env.prod`; currently
ends with `builder commera`) and runs `bench migrate`. Keep `builder` installed: `commera/hooks.py`
declares it a required app.

Fast iteration: add a temporary compose override that bind-mounts this directory over
`/home/frappe/frappe-bench/apps/commera` (the parent dev stack does this for `pos_next` and
`custom_hr`), build the assets (`yarn build` on the host or in the container), and remove the mount
before the final rebuild. Do not leave a permanent mount behind.

Disk: the Docker VM, not the macOS host, is the limit. Check with
`docker run --rm alpine df -h /`; `docker builder prune -f` frees build cache. An image rebuild
needs roughly 15 GB free.

## Fork-specific changes (keep on upstream sync)

These are deliberate; expect conflicts when merging upstream.

1. **Payment Gateways module renamed** — `commera/payment_gateways/` moved to
   `commera/commera_payment_gateways/`, module name `Commera Payment Gateways` (modules.txt,
   doctype JSON, imports, hooks, docs). The dev site has the `payments` app, which owns
   `Payment Gateways`. Commit `a8024068`.
2. **ERPNext 16.51 / Frappe 16.52 compatibility shims** — commit `6393c9de`:
   `validate_price_list_country` (Commera Market), `find_party_account` -> `get_party_account`
   (invoice currency), `strip_surrogates` (SQLite search), `is_v2_site` (cloud/onboarding).
   Remove them only after prod is upgraded to 16.6x; dev does not need them.
3. The parent prod image excludes `helpdesk` (`APP_EXCLUDE=helpdesk` in the parent compose) because
   its desk build needs a newer `@framework/ui` than the v16.51.1 base. Not a Commera requirement.
4. The parent `custom_hr` has a local commit `ddc7053` that guards a missing
   `Overtime Type.disabled` column; prod migrate needs it. It is not pushed to
   `MuhArdhan/custom_hr`.

Upstream sync: `git fetch upstream && git merge upstream/develop`; re-apply the rename and the
shims on conflict, then rebuild and re-verify both sites.

## Repo layout

| Path | Content |
|---|---|
| `commera/` | Python app: hooks, doctypes, patches, www, templates, api, search, themes |
| `commera/commera_payment_gateways/` | renamed gateway module |
| `dashboard/` | Vue 3 + Frappe UI merchant SPA; **read `dashboard/CLAUDE.md` before editing** |
| `commera/builder_plugin/` | Frappe Builder theme bar |
| `core_plugins/` | optional per-app plugin definitions |
| `packages/` | storefront and plugin-kit JS packages |
| `e2e/` | Playwright money-path tests (own npm package) |
| `docs/implementation/` | feature docs; read the relevant one before changing a domain |
| `scripts/` | repo tooling (`check_comment_length.py`, case generators) |

## Commands

```bash
# Python lint/format (root; pre-commit also runs these)
ruff check .
ruff format .
pre-commit run --all-files

# Frontend build (what the image runs)
yarn install
yarn build
yarn dev                 # dashboard dev server

# Dashboard unit tests
cd dashboard && yarn test:unit

# Backend tests — use a SCRATCH site, never dev/prod
bench --site <scratch-site> set-config allow_tests true
bench --site <scratch-site> run-tests --app commera
bench --site <scratch-site> run-tests --app commera --module commera.tests.test_invoice_currency
```

In Docker, prefix bench commands from the parent: `docker/erp bench dev --site <site> ...`.
Do not run the test suite against `dev.localhost` or `erp.localhost`: they hold production data.
The upstream CI (`.github/workflows/ci.yml`) builds a fresh `test_site`; do the same in a scratch
site.

E2E: see `e2e/README.md`; it needs a seeded site
(`bench --site <site> execute commera.tests.e2e_support.seed`) and Playwright. Never seed dev/prod.

Lint gates: pre-commit (ruff, biome, comment length), jscpd duplication (`npm run dupes`), and the
dashboard build. `dashboard/` is excluded from the root pre-commit and follows `dashboard/CLAUDE.md`.

## Conventions

- AGPL-3.0. Keep the licence and the source available; this is a network-served product.
- Work on `develop`; `origin` is your fork. `upstream` is read-only for cherry-picks; never push
  upstream.
- Conventional Commits with a scope: `fix(compat): ...`, `feat(dashboard): ...`. Description in
  Indonesian per the Roti Ropi policy; code, comments and these docs in English.
- Commit and push only with explicit approval. Do not commit `.env`, secrets, `node_modules`, or
  generated build output. `commera/public/css/tailwind.css` is tracked upstream but regenerated by
  `yarn build`; review its diff, do not hand-edit it.
- Comments explain *why*, max two lines (`scripts/check_comment_length.py`). A deliberate shortcut
  gets `# ponytail: <ceiling>, <trigger>` (or the language's comment form).
- Read `docs/implementation/<topic>.md` before changing a domain; it states the intended behaviour.
- Parent repo rules win for Docker and sites: `../../../../AGENTS.md` and
  `../../../../PROJECT_STATE.md`.

## Handover state (2026-12-09)

- `builder` + `commera` installed on both sites; dashboard `/commera` returns 200 on both.
- Storefront `/products` returns 503: no market, theme or settings yet. Next: configure country,
  currency, language, market and theme in `/commera`, publish, then test storefront and checkout.
- Optional: upgrade the prod base to 16.6x and delete the compatibility shims; push the parent
  `custom_hr` commit to `MuhArdhan/custom_hr`.
- The image build uses the working tree, so commit before a rebuild if you need a reproducible
  image.
