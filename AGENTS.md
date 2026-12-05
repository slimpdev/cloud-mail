# Instructions for work on the JustOutGames Cloud Mail fork

Read JOGS_CUSTOMIZATIONS.md before updating or editing this repository.

- Production branch: main; Cloudflare automatically deploys pushes to main. Do not merge or deploy upstream updates without owner review.
- Preserve the local Wrangler bindings, keep_vars, the custom dark-theme renderer and original-appearance toggle, and existing email HTML sanitization and proxy protections.
- Never put secrets into repository files or workflow logs. Do not read or change production credentials, mail contents, databases, DNS, or Cloudflare settings unless explicitly authorized.
- Use the review-only upstream workflow for stable releases. Do not force-sync, force-push, auto-merge, or discard local changes.
- Resolve conflicts in a separate branch, incorporate upstream security fixes, review workflow changes, validate configuration, install locked dependencies, and run Wrangler dry-run. Do not use the mail-worker package test script: it invokes a real deploy.
- Preserve upstream commit ancestry using a merge commit. Review schema changes and back up data before any migration.
- Report actual build/deploy status separately; do not claim a live test based solely on a successful build.
