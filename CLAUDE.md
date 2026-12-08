# Notes for Claude

The product, stack, commands and deployment are in [README.md](README.md). This file holds what an agent needs on top of that.

## Background

- v2 rebuild of the NGT sign lookup site gebaren.franklippes.com. A personal project, run as lightweight production.
- The original brief lives outside this repo, in the sibling folder `../Franklippes-com/prompts/gebaren-v2.md`. The v1 code and its build are backed up in `../Franklippes-com/_backup/gebaren-v1/`.
- The plan and its decisions (sources, edge cache instead of R2, risks) are in [docs/plan.md](docs/plan.md). The design choice (direction A "Stilte") is in [design/README.md](design/README.md).

## History

All phase gates of the rebuild are done:

1. Research and plan, approved 2026-11-14.
2. Three design mockups; direction A was picked.
3. Build: PR fdlrules4ever/gebaren#1, merged 2026-11-14. Workers Builds deploys `main`.
4. Domain switch (2026-11-14): `routes` with `custom_domain: true` in `wrangler.jsonc`. Wrangler in CI moves a custom domain away from another Worker by itself.
5. Phone check and cleanup (2026-11-15): the old Worker `franklippes-gebaren` and the R2 files under `franklippes-com/gebaren/` were deleted, after a backup to `../Franklippes-com/_backup/gebaren-v1/build/`.

## Working rules

- **Ask before each big step.** The owner wants to approve a plan or direction before work on it starts, and to give an explicit OK before anything is deleted in Cloudflare.
- **Keep the workflow simple:** no preview builds or preview URLs. Run `pnpm verify` locally, push or merge to `main`, then `pnpm smoke https://gebaren.franklippes.com`.
- **Smoke-test on the custom domain.** The edge cache works there, but not on `*.workers.dev`.
- **Commits use the GitHub no-reply address**, set in the repo-local git config. Keep it that way.
- **Never key phone behaviour to the `hover`/`pointer` media features.** Samsung Internet on Galaxy phones reports a fine pointer that can hover. Detect phones and tablets by UA client hints / user agent instead (see the README, "Shortcuts help only with a keyboard").
- **Don't read wrangler's OAuth token** to call the Cloudflare API directly; the auto-mode classifier blocks it. Use `wrangler` commands, or ask the owner to act in the dashboard.
- **Windows shell:** run git, gh and pnpm through PowerShell. PowerShell names are case-insensitive, so a helper function called `Git` calls itself; name helpers like `Invoke-Git`.
