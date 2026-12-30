# JustOutGames Mail — local customizations and update procedure

Production: https://mail.justoutgames.com  
Upstream: https://github.com/maillab/cloud-mail  
Fork: https://github.com/slimpdev/cloud-mail

## Preserve these customizations

- `mail-worker/wrangler.toml`: Worker name `cloud-mail`, `keep_vars = true`, D1 binding `db` to `jogs-mail-db` (82582cc0-54e6-4c87-9b78-e0be436594bd), KV binding `kv` (55bf40a5b3db43478dbd78354b370423), R2 binding `r2` to `jogs-mail-attachments`, Workers AI `ai`, assets `assets`, Durable Object `ws` / MailHub, and Email Routing forward binding `forward`. Original local config commit: 37151909437d23a3f34f829e5f9d5e74c655b912.
- `mail-vue/src/components/shadow-html/index.vue`: theme-aware HTML rendering, contrast correction for neutral backgrounds, original-appearance switch, no gray overlay, original image colors and existing sanitization. Original local UI commit: 2bf4254fa0c8ef390d2bf609602517a46a14451d.
- Do not commit credentials. JWT secret, passwords, and sending API credentials are managed in Cloudflare / application settings, not Git.
- Cloudflare Email Routing and Resend configuration are not managed by the updater.
- Since v3.7.0, database schema initialization runs automatically on the first API call or incoming email when the cached settings version changes. The old `/api/init/<secret>` endpoint is removed. Before merging a schema-changing release, export D1 and back up R2; the code rollback alone is not a database rollback. Existing sessions may require re-login. The default trash retention is 30 days.

## Routine update

The workflow `.github/workflows/upstream-sync.yml` runs daily at 06:17 UTC and can also be started manually. It fetches the latest stable GitHub release of maillab/cloud-mail, merges its commit into a candidate based on main, refuses to overwrite protected files, and checks configuration and the frontend/Worker build without deploying.

1. Enable Actions on this fork and allow GitHub Actions to create pull requests in Settings > Actions > General. No personal access token or Cloudflare token is needed.
2. Run JOGS - Upstream release sync manually with validate_current checked to test the current main without creating a branch/PR.
3. Run again without validate_current to check the latest release. If no release is newer, the workflow reports that main is up to date.
4. Review the PR, its exact validated commit, the linked run, and upstream release notes. Do not merge a failing/draft PR or a PR whose head/base changed since validation without fresh verification.
5. Review D1 schema migrations, take backups before schema changes and plan any required migration separately. Do not assume a code rollback can undo a database migration.
6. Merge with **Create a merge commit** (not squash or rebase), to preserve upstream ancestry. Only then should Cloudflare's existing main-branch integration deploy production. Keep preview builds disabled.
7. Confirm Cloudflare reports Ready, production bindings/variables remain correct, and test login, send/receive, attachments, dark and original appearance.

## If automatic update stops

Merge conflicts and changes to protected files (.github/workflows, .github/actions, Wrangler, the custom mail renderer and local documentation) are deliberately not resolved automatically. The Actions summary lists the affected paths. Prepare a separate review branch from current main, merge the relevant upstream release tag, manually combine legitimate upstream changes with local configuration and UI customizations, review incoming workflows, and build before opening/merging a PR. Push the reviewed candidate to `upstream-sync/<upstream commit SHA>` to trigger the read-only `JOGS - Candidate validation` workflow (the same build check used by the scheduled updater). Never use force sync or choose all upstream changes blindly.

A clean update candidate is named upstream-sync/<upstream commit SHA>. The workflow does not overwrite differing existing branches. A failed PR creation can be retried if the existing candidate is identical and has the expected ancestry. Existing open PRs for the same release are not duplicated. When a new upstream release arrives, close obsolete update PRs after review. If the branch or main changes after validation, run the configuration check and equivalent dry-run build on the final candidate again; the old run is not proof of the new code.

The automated checks are static checks and a build, not a browser test or a production delivery test. On a public repository scheduled workflows can be disabled after prolonged inactivity; check Actions periodically. This workflow does not manage backups or database migrations, merge PRs, or deploy to Cloudflare itself.
