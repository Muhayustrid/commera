@AGENTS.md

## Claude-specific

- Root `AGENTS.md` is the canonical handover. This file only adds Claude Code notes.
- `dashboard/CLAUDE.md` overrides the root for everything under `dashboard/`; read it before
  touching the merchant SPA.
- Do not run tests, `bench migrate`, or data-writing scripts against `dev.localhost` or
  `erp.localhost`: they hold production data. Use a scratch site.
- Do not commit, push, rebuild prod, or delete Docker volumes without explicit approval.
- Verify with the commands in `AGENTS.md`; report the exact commands and their output.
