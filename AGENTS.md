# Agent notes

One More Cleaner: bilingual (EN/FR) PHP marketing site for onemorecleaner.com (see [README.md](README.md)). Tasks live in GitHub Issues.

## Hard rules

- **A push to `main` deploys to production.** `.github/workflows/deploy.yml` uploads `en/` and `fr/` to the GoDaddy cPanel host over FTPS. Land changes by pull request, and only merge when the change is meant to go live. Never push to `main` directly, and do not trigger the deploy workflow manually without Adam's go-ahead.
- Never change the deploy secrets (`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`, `FTP_SERVER_DIR`), hosting, DNS or billing without Adam's explicit go-ahead. Never print or commit their values.
- Keep `dangerous-clean-slate: false` in the deploy workflow. Turning it on deletes files on the server.
- Missing facts are flagged, not invented.

## Decisions

Docs policy: [`.cursor/rules/docs.mdc`](.cursor/rules/docs.mdc). Open decisions go in `docs/open-decisions.md`; made decisions go in the doc they change plus one dated line in `docs/DECISIONS.md`. Create either file when first needed.
