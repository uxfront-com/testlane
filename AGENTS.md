# Testlane

`@uxfront/testlane` is a CLI that turns any branch, PR or commit of a configured project into its own git worktree, with its dependencies installed, its seed files copied and its own ports, so you can run, test or open it without touching your main checkout. It's published to npm. Testlane is one of the tools UXFront shares across its projects, beside the site kit and the shared configs: in the [UXFront vision](https://github.com/uxfront-com/.github/blob/main/VISION.md)'s words, "a CLI that turns any branch or pull request of a project into a workspace of its own that you can run". `DESIGN.md` is the source of truth for behaviour and scope, and it wins over this file.

## Layout

| Path                                     | What it is                                                                                                                                                                                                                                                                 |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/`, `bin/`                           | The CLI, in TypeScript compiled to `dist/` by `pnpm run build` (`tsconfig.build.json`). `src/mcp/` is its MCP server (ADR-003). `@uxfront/testlane`, the only published package, at the repository root                                                                     |
| `test/unit/`, `test/integration/`        | Vitest. The integration tests run the CLI's `main()` against fixture repositories (`test/fixtures.ts`), and a few spawn the built CLI                                                                                                                                       |
| `apps/docs`                              | `@uxfront/docs` (private): the docs site at `testlane.dev`, a Nuxt app on `@uxfront/layer-ui` and `@uxfront/layer-docs` (Docus), with a `@uxfront/scene` homepage. Its `build` writes `apps/docs/.output/`, its `generate` writes `apps/docs/dist/` and its `lighthouse` writes `apps/docs/.lighthouseci/`. `apps/docs/AGENTS.md` has the rest |
| `wrangler.jsonc`                         | The Cloudflare Worker that serves the docs' static build from `apps/docs/dist`. It sits at the root because the deploy runs from there                                                                                                                                       |
| `DESIGN.md`, `docs/adrs/`                | The design, which is the source of truth for behaviour and scope, and the decisions                                                                                                                                                                                        |
| `.changeset/`, `docs/release-runbook.md` | Changesets and how a release runs and rolls back                                                                                                                                                                                                                           |

One pnpm workspace holds both packages (`pnpm-workspace.yaml`, whose `.` entry lets Changesets see the root package), on the pnpm version in `package.json`'s `packageManager` field. A verb, flag, exit code, config key, template variable, `TESTLANE_*` variable or `--json` field is public API.

## Commands

Install both packages from the root with `pnpm install`. Then the gate, everything CI runs on a pull request that your machine can run. Run it from a clean checkout, since a stale `dist/` or `node_modules/.cache` can hide a packaging failure:

```bash
pnpm install --frozen-lockfile && pnpm run typecheck && pnpm run build && pnpm test && pnpm run format:check && pnpm run lint && pnpm --filter @uxfront/docs run test && NODE_OPTIONS=--max-old-space-size=4096 NUXT_TELEMETRY_DISABLED=1 pnpm --filter @uxfront/docs run build && rm -rf apps/docs/.output && WORKERS_CI=1 NODE_OPTIONS=--max-old-space-size=4096 NUXT_TELEMETRY_DISABLED=1 pnpm --filter @uxfront/docs run generate && pnpm --filter @uxfront/docs check:seo  # the gate
```

These stay with CI:

- **`Changeset present`** diffs the PR against its base: a change to `src/`, `bin/`, `package.json`, `tsconfig.build.json`, `README.md` or `DESIGN.md` needs a file in `.changeset/`. Check it by hand with `git diff --name-only origin/<base>...HEAD`.
- **`node 22 (floor)`** runs the typecheck, build and tests on Node 22, while your machine runs the line in `.node-version`, 24.
- **`Detect changes`** decides, with the shared changes action from `uxfront-com/.github` and the path lists in `ci.yml`, whether the `node …` legs, `Lint and format` and `docs build` run. A change that touches none of a job's paths, like a Markdown-only PR or the Version Packages PR and its merge, skips that job.
- **`docs build`** builds the docs only when `apps/docs/`, `src/`, `package.json`, `tsconfig.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `.node-version` or `.github/workflows/ci.yml` changed. The gate always runs that half.
- **`CI Success`** gathers every job's result, and fails when one failed or was cancelled. It's the check to require, since a skipped `node …` leg reports under its unexpanded name.
- **`Workers Builds: testlane`**, from Cloudflare, builds and deploys a preview of every pushed branch.
- **Lighthouse** runs nightly (`.github/workflows/lighthouse.yml`). `pnpm --filter @uxfront/docs lighthouse` runs it on the static build, with Google Chrome.

The narrower loops:

- **One test file:** `pnpm exec vitest run test/integration/lifecycle.test.ts`, with `-t "<name>"` to pick tests. `test/global-setup.ts` builds `dist/` once per run for the files that spawn the built CLI, so the tests need no `pnpm run build` first.
- **The CLI you built:** `node dist/bin/testlane.js help`. `pnpm run dev` builds and runs it once and exits.
- **The docs site:** its commands and traps are in `apps/docs/AGENTS.md`. `pnpm --filter @uxfront/docs dev` and `preview` never exit.

## Rules

- The CLI supports Node 22 or later (`engines.node` in `package.json`): CI tests on Node 22, the floor, and on the line in `.node-version`, 24. No new runtime dependency without an ADR (ADR-001).
- Behaviour matches `DESIGN.md`, and a change in behaviour updates its section. A decision an ADR made reopens only with a new ADR.
- Every verb and flag is in `src/cli/help.ts`, `src/commands/completions.ts`, the README's verb tables and `apps/docs/content/docs/4.cli/`. `test/integration/packaging.test.ts` checks that every promised verb survives the build.
- A process a command starts belongs to it: `run` keeps the foreground, and `start` records the PID and its start time, so `stop` never signals a reused PID.
- Under `--json`, nothing but the JSON goes on stdout: setup and hook output goes to stderr.
- Testlane never signals a process without checking it's still the one it recorded (its PID and its `ps -o lstart=` start time), and `stop` signals the process group, not only the PID.
- New behaviour has a test, unit for parsing and pure logic, and integration on the fixtures in `test/fixtures.ts` for anything that touches git, the state or a process. Exit codes match the README's table. Errors print as `error(E_CODE): message`, with a `hint:` line when one applies.
- No process outlives a test. Every test stops what it started in an `afterEach`, which kills each PID and its group, and its servers are `node -e` one-liners on `$TESTLANE_PORT`.
- An invalid config file fails `testlane config validate` with every error at once, and a new key has its default in `DESIGN.md` §5.4 and the README's project file.
- A workflow change keeps `permissions` as narrow as they are, `id-token: write` only in the release job, and `.github/workflows/changesets.yml` named and placed as it is, since npm trusted publishing is bound to that file. A change to the `Changeset present` job's path list never lets a change to the published package through without a changeset.
- Never commit `dist/`, `node_modules/`, `apps/docs/.nuxt/` or `apps/docs/.output/`.

## Things that change together

One change touches these files together:

- A verb or flag: `src/cli/help.ts`, `src/commands/completions.ts`, the README's verb tables and `apps/docs/content/docs/4.cli/`.
- A change in behaviour: its `DESIGN.md` section.
- A change to `src/`, `bin/`, `package.json`, `tsconfig.build.json`, `README.md` or `DESIGN.md`: a changeset.

Two changes to one of these surfaces collide, so land them one at a time:

- Grammar and parsing (`src/main.ts`, `src/cli/`, `src/commands/completions.ts`): one change at a time, each with its `DESIGN.md` §4 update.
- Config schema (`src/config/schema.ts`, `src/config/load.ts`): schema changes go before the verbs that read them.
- State and locking (`src/core/state.ts`, `src/core/remove.ts`): one change at a time.
- Process lifecycle (`src/lib/proc.ts`, `src/core/supervise.ts`, `src/commands/lifecycle.ts`, `src/commands/process.ts`): one change at a time, with the lifecycle tests run in full.
- `DESIGN.md` and the README's verb tables: order changes to one section.
- `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`: one dependency change at a time.

## Releases

A merge to `main` with changesets pending opens or updates the "Version Packages" PR (`changeset-release/main`), which `.github/workflows/changesets.yml` manages. Merging that PR leaves `.changeset/` empty, and the workflow then publishes `@uxfront/testlane` to npm, pushes the tag and creates the GitHub release (`.changeset/README.md`: "Merging is publishing"). Never touch the "Version Packages" PR. Nobody cuts a tag, and nobody runs `npm publish`.

Changesets never versions or publishes `apps/docs`, which deploys through Cloudflare Workers Builds on a merge to `main` (`apps/docs/AGENTS.md`).

A PR that changes `src/`, `bin/`, `package.json`, `tsconfig.build.json`, `README.md` or `DESIGN.md` needs a changeset, and CI's `Changeset present` job fails without it. The format is front matter with `"@uxfront/testlane": patch | minor | major`, then a paragraph for the people who install the CLI: what they can do now, and what changes for them. A new verb, flag or config key is a `minor`, and a change to an existing one's behaviour that a user's script can see is a `major`, the owner's call. A change with no visible effect takes an empty changeset (front matter with no package line). A change only to `apps/docs`, tests or workflows needs none.

## Commits and pull requests

- Scopes, from the history: `cli`, `setup`, `config`, `doctor`, `docs`, `release`. `docs` covers the docs site and the Markdown guides: a change to their text is `docs:` with no scope, and a change to the docs site's code or dependencies takes the scope, like `chore(docs): …`. Workflow changes are `ci:`, and `chore(release)` belongs to the release bot. Example: `feat(cli): add start, stop, logs and ps`.
- No PR template: **What changed** in the body is prose, with the problem, the change and how it was checked.

## Where to look next

- `README.md` and `DESIGN.md`, first. `DESIGN.md` wins on behaviour, so read its sections on what you change: §4 grammar, §5 configuration, §8 lifecycle and state, §9 one entry per verb, §17 testing and §19 the implementation gotchas.
- `docs/adrs/README.md`, before reopening a decision: ADR-001 freezes the dependency budget and keeps CLI parsing hand-rolled, ADR-002 keeps Node and compiled TypeScript, and ADR-003 adds the MCP server with no new dependency.
- `.changeset/README.md`, before writing a changeset, and `docs/release-runbook.md` for a release change.
- `apps/docs/AGENTS.md` for the docs site's commands and traps, and `apps/docs/README.md` for writing a page and deploying.

## Probes

These caught leaks and broken behaviour before. Run the ones your change could get wrong:

- **Lifecycle:** run `test/integration/lifecycle.test.ts` three times in a row, since a leaked lock or port shows only on a later run. After the suite, `pgrep -fl "createServer"` prints nothing.
- **By hand:** try the built CLI against a throwaway config, never your own `~/.testlane` and `~/.local/state/testlane`: `TESTLANE_CONFIG_DIR=<tmp>/config XDG_STATE_HOME=<tmp>/state node dist/bin/testlane.js …`, with a project file that sets `repo_path` and `worktrees_path` under `<tmp>`, since there's no `defaults.toml` to derive them from. A project whose `repo` is `git@github.com:uxfront-com/testlane.git` and whose command is a `node -e` server on `$TESTLANE_PORT` exercises `start`, `ps`, `curl http://127.0.0.1:<port>/`, `logs`, `stop` and `rm --yes`. Stop and remove all of it when you're done.
