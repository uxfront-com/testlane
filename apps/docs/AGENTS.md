# The docs site

`@uxfront/docs` is the private Nuxt site for `testlane.dev`. This file has what a change to the site needs: the commands as CI runs them, the traps and the deploy rules. `README.md`, beside this file, says how to write a page and how the site deploys, and the root `AGENTS.md` has the gate and the rules for the whole repository.

## Commands

Run them from the repository root, since the site shares its lockfile with the workspace. CI's `docs build` job runs these, in this order:

```bash
pnpm install --frozen-lockfile --filter @uxfront/docs
pnpm --filter @uxfront/docs run test
NODE_OPTIONS=--max-old-space-size=4096 NUXT_TELEMETRY_DISABLED=1 pnpm --filter @uxfront/docs run build
rm -rf apps/docs/.output
WORKERS_CI=1 NODE_OPTIONS=--max-old-space-size=4096 NUXT_TELEMETRY_DISABLED=1 pnpm --filter @uxfront/docs run generate
pnpm --filter @uxfront/docs check:seo
```

- **`build`** prerenders every page, fails on one that 404s (`failOnError`) and writes a Nitro server to `apps/docs/.output/`.
- **`generate` with `WORKERS_CI` set** is the production build: a static site in `apps/docs/dist`, which `check:seo` reads. Remove `apps/docs/.output` first, since Nitro's prerenderer serves the files it finds in `.output/public`, and the homepage would come out as the server build's page.
- **`dev` and `preview`** never exit.

## Traps

These catch people out:

- `pnpm --filter @uxfront/docs run typecheck` is red on `main`, with errors inside `docus` and in `apps/docs` itself, so CI leaves it out. Compare its errors with `main`'s before you read any of them as your change's.
- The docs build's note about `sharp` binaries for `darwin-arm64` is an info line, not a failure.
- The sitemap's dates come from git (`modules/git-dates.ts`). A shallow clone fetches its full history first. With `WORKERS_CI` set, `generate` fails when git can't give a date, so commit a new page before you run the gate. Without it, the build only warns.

## Rules

- Changesets never versions or publishes `apps/docs`.
- A new page is reachable from the navigation, since the prerender fails only on a link that 404s.
- The site deploys through Cloudflare Workers Builds on the Worker `testlane`: a merge to `main` deploys its static build to `testlane.dev`, and every other branch gets a preview. The Worker's config is `wrangler.jsonc` at the repository root, and its build settings live in the Cloudflare dashboard (`README.md`, "Deploying").
- Never run `wrangler deploy` or `wrangler preview` by hand: each uploads to the Worker that serves `testlane.dev`. `npx wrangler dev` only serves your machine.
- A build without `WORKERS_CI` keeps Nitro's server output, which `apps/docs/Dockerfile` and `apps/docs/nixpacks.toml` build.
