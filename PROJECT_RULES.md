# PROJECT_RULES.md

<!--
PROJECT_RULES.md records the repository's current, enforceable operating contract. Describe what
exists and how contributors work with it today. Product aspirations, future capabilities, and
unresolved product decisions belong in VISION.md.

Keep the top-level sections below in this order. If an enforceable repository rule does not fit a
canonical section, add a descriptive third-level heading under "Additional Project Rules" rather
than creating another second-level section. Do not hard-code tool, dependency, platform, or
release versions; point to the authoritative manifest or configuration instead.

Follow the "Vision and Project Rules" section of conventions/nova.md: describe the present only,
write no counts, do not restate rules owned by CLAUDE.md, AGENTS.md, or conventions/*.md, and
keep this guide comment under any section that has no content yet instead of writing filler.
-->

## Project Identity

### Name and Description

- **Project name:** Lock Inactive Threads (`lock-inactive-threads`)
- **Description:** A GitHub Action that locks closed issues and pull requests once they go quiet.
- **Primary languages:** TypeScript
- **Frameworks / runtimes:** GitHub Actions on the runtime declared in `action.yml`; Docusaurus with the Nova preset for the documentation site; Node.js for local development

### Repository URL

- **URL:** https://github.com/mrjackyliang/lock-inactive-threads

## Repository Structure

### Repository Layout

```text
lock-inactive-threads/
├── .changelog/          — Pending changelog fragments recorded by `nova utility changelog`
├── .github/             — Nova-generated workflows and issue templates, plus funding metadata
├── apps/
│   └── docs/            — Docusaurus documentation workspace
├── assets/              — Project-owned supporting assets consumed by project tooling
├── conventions/         — Nova-generated coding conventions
├── packages/
│   └── lock-inactive-threads/ — The action package: source, tests, type declarations, and changelog
├── scripts/             — Root maintenance scripts (Nova linking)
├── tests/               — Root project-contract tests
├── action.yml           — GitHub Action metadata (inputs, outputs, branding, runtime)
├── nova.config.json     — Nova project, workspace, workflow, and environment configuration
├── package.json         — Root workspace manifest and orchestration scripts
└── SPONSOR_EXEMPT       — Exemption list for the sponsor-check workflow
```

### Source Structure

`packages/lock-inactive-threads/src/` holds the action:

- The source root holds the action entry point and the orchestrator that reads configuration and context and owns the run-level error boundary.
- `lib/` owns the lock flow, the Zod input schema, and the GitHub API and input helpers.
- `tests/` mirrors the source tree with Vitest suites, plus the Nova dotenv and type-declaration suites.
- `types/` mirrors the source tree with per-module type declarations; `shared.d.ts` holds the shared thread domain types.

`apps/docs/` holds the documentation site: `docs/` (overview, getting started, reference), `blog/`, `src/` (homepage, tests, types), and `static/` (icons, images, thumbnails).

### Key Files

| File                                                | Purpose                                                                                                  | When to modify                                                        |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| `action.yml`                                        | Action metadata (inputs, outputs, branding, runtime)                                                     | Adding or changing inputs or outputs, branding, or the runner runtime |
| `packages/lock-inactive-threads/src/lib/action.ts`  | Lock orchestration: dry run, duplicate and already-locked skips, comment-then-lock loop, `result` output | Changing the lock flow, dry-run behavior, or logging                  |
| `packages/lock-inactive-threads/src/lib/utility.ts` | Input reading, run context, search with pagination, live lock-state check, comment and lock calls        | Changing the search query, pagination, or GitHub API calls            |
| `packages/lock-inactive-threads/src/lib/schema.ts`  | Zod input schema (coercion, defaults, lock-reason enums)                                                 | Changing input shapes, defaults, or allowed values                    |
| `packages/lock-inactive-threads/package.json`       | Action package manifest and build scripts                                                                | Adding dependencies or changing scripts                               |
| `apps/docs/docs/reference/inputs.mdx`               | Public input reference                                                                                   | Whenever an input, default, or allowed value changes                  |
| `apps/docs/docusaurus.config.ts`                    | Documentation site configuration                                                                         | Changing docs metadata, navigation, or deployment                     |
| `nova.config.json`                                  | Workspaces, workflows, publish targets, and the package's local `INPUT_*` variables                      | Changing workspaces, workflows, release settings, or input defaults   |

## Build and Tooling

### Prerequisites

| Tool           | Version source                       | Purpose                                            |
|----------------|--------------------------------------|----------------------------------------------------|
| Node.js        | Root `package.json` `engines`        | Local development, builds, and local action runs   |
| npm            | Root `package.json` `packageManager` | Workspace-aware package manager                    |
| Action runtime | `action.yml` `runs.using`            | Runtime used by consuming GitHub Actions workflows |

### Commands

All commands run from the repository root.

| Command             | What it does                                                                                                                   |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `npm install`       | Install every workspace; the action package's `postinstall` builds the action bundle                                           |
| `npm run dev`       | Run the action locally through `@github/local-action` (reading the package `.env`) and start the docs dev server               |
| `npm run prod`      | Check and build the docs workspace, then serve the built site                                                                  |
| `npm run check`     | Run the root lint, type checks, and Vitest suites, then the action and docs workspace checks                                   |
| `npm run build`     | Bundle the action with `@vercel/ncc` into the package `build/`, build the docs site, and assemble the `documentation` artifact |
| `npm run deploy`    | Runs nothing: no workspace defines a `deploy` script. Releases are deployed by the publish workflow                            |
| `npm run clean`     | Clean the docs workspace and the assembled `build/` artifacts; the action package defines no `clean`                           |
| `npm run changelog` | Record changelog fragments, or preview and cut releases, through Nova                                                          |
| `npm run recipes`   | Apply the recipes enabled in `nova.config.json`                                                                                |

### Environment Variables

The action reads its inputs as `INPUT_*` variables. On GitHub they come from the workflow `with:` block; for local runs they come from `packages/lock-inactive-threads/.env`. Nova generates `packages/lock-inactive-threads/.env.sample` from the package's variables in `nova.config.json`.

| Variable                                               | Required | Sensitive | Purpose                                                                   |
|--------------------------------------------------------|----------|-----------|---------------------------------------------------------------------------|
| `INPUT_GITHUB_TOKEN`                                   | Yes      | Yes       | Token used to search, comment on, and lock issues and pull requests       |
| `INPUT_ISSUE_COMMENT` / `INPUT_PR_COMMENT`             | No       | No        | Closing comments; an empty value falls back to the built-in default       |
| `INPUT_ISSUE_INACTIVE_DAYS` / `INPUT_PR_INACTIVE_DAYS` | No       | No        | Inactivity windows in days (default `30`)                                 |
| `INPUT_ISSUE_LOCK_REASON` / `INPUT_PR_LOCK_REASON`     | No       | No        | Lock reasons (default `resolved`)                                         |
| `INPUT_EXCLUDE_LABELS`                                 | No       | No        | Comma-delimited labels to exclude from locking                            |
| `INPUT_LOG_OUTPUT`                                     | No       | No        | Detailed logging toggle (default `true`)                                  |
| `INPUT_DRY_RUN`                                        | No       | No        | Preview mode toggle (default `false`)                                     |
| `ACTIONS_RUNNER_DEBUG` / `ACTIONS_STEP_DEBUG`          | No       | No        | GitHub Actions debug logging during local runs                            |
| `NODE_ENV`, `LOG_LEVEL`, `LOG_TIME`                    | No       | No        | Nova CLI settings from the generated root and package `.env.sample` files |

The sponsor-check workflow reads `SGS_`-prefixed repository variables, declared in `.github/workflows/nova-check-sponsor-gated-issues-sponsor-check.yml`.

## Workspace Rules

### Workspace Inventory

Workspaces are declared under `workspaces` in `nova.config.json`.

| Workspace                          | Name                            | Role    | Policy    | Responsibility                                                      |
|------------------------------------|---------------------------------|---------|-----------|---------------------------------------------------------------------|
| `./`                               | `lock-inactive-threads-project` | project | freezable | Root orchestration, project-contract tests, and maintenance scripts |
| `./apps/docs`                      | `lock-inactive-threads-docs`    | docs    | freezable | Documentation site deployed to GitHub Pages                         |
| `./packages/lock-inactive-threads` | `lock-inactive-threads`         | package | trackable | The GitHub Action source and bundle                                 |

### Versioning and Release Model

- Only the action package is versioned; the root and docs workspaces are freezable. The version strategy and lock-step setting live under `settings` in `nova.config.json`.
- Release notes go to `packages/lock-inactive-threads/CHANGELOG.md`, which Nova generates from `.changelog/` fragments in the workspace order set by `settings.changelog.workspaceOrder`.
- Consumers reference a release tag or the floating major tag. The publish workflow points both at a commit on the `releases` branch, not at `main`.

### Manifest and Configuration Rules

- `action.yml` is edited directly for inputs, outputs, branding, and `runs`. Its `name`, `description`, and `author` are synced from `nova.config.json` by the `github-action sync-identity` recipe.
- Keep `runs.main` pointing at the package bundle (`./packages/lock-inactive-threads/build/index.js`). The publish workflow rewrites it to the bundled entry in the release tree.
- Keep every input in step across `action.yml`, the package's `INPUT_*` variables in `nova.config.json`, the Zod schema in `src/lib/schema.ts`, `getConfig` in `src/lib/utility.ts`, and `apps/docs/docs/reference/inputs.mdx`. A missed copy breaks defaults, local runs, or the docs.

### Naming Conventions

| Entity             | Convention                 | Example                          |
|--------------------|----------------------------|----------------------------------|
| Action inputs      | SCREAMING_SNAKE_CASE       | `ISSUE_INACTIVE_DAYS`, `DRY_RUN` |
| Config keys (Zod)  | camelCase                  | `issueInactiveDays`, `dryRun`    |
| Thread type values | kebab-case string literals | `'issue'`, `'pull-request'`      |

### Do / Don't

**Do:**
- Validate all raw inputs through `configuration.parse` before use; nothing downstream should read `core.getInput` values directly.
- Respect `dryRun` in any new mutating code path. Dry run must log intent and change nothing.
- Log through `@actions/core` (`core.info`, `core.startGroup`) so output renders correctly in the Actions UI.

**Don't:**
- Don't add runtime dependencies casually. Everything is bundled into the package `build/index.js` by `@vercel/ncc`, so each dependency grows the shipped bundle.
- Don't widen the search query beyond `is:closed is:unlocked` without a deliberate decision; the action is scoped to closed, unlocked threads by design.

## Architecture and Data

### Architecture

Linear GitHub Action pipeline with a single entry point:

```text
GitHub Actions runner / local-action (npm run dev)
  |
  v
src/index.ts        - entry point, calls runAction
  |
  v
src/run.ts          - runAction: read config and context, log groups, run-level try/catch
  |
  v
src/lib/action.ts   - lockInactiveThreads: dry run, or check, comment, and lock per thread
  |
  v
src/lib/utility.ts  - Octokit calls: search, issue read, createComment, lock
```

### Data Flow and Ownership

1. **Input** — `core.getInput` reads the action inputs (from `with:` on GitHub, or `.env` locally). Module: `src/lib/utility.ts` (`getConfig`).
2. **Validation** — `configuration.parse` coerces day counts to numbers, converts boolean strings, splits and trims labels, and applies default comments and lock reasons. Module: `src/lib/schema.ts`.
3. **Discovery** — A search query (`repo:<owner>/<repo> is:issue|is:pr is:closed is:unlocked updated:<=<date> -label:"..."`) runs through the GitHub search API, sorted by oldest update, paginated up to 10 pages of 100 per type. Results of the wrong type are skipped with a warning, and thread numbers already returned by the other search are skipped. Modules: `src/lib/utility.ts` (`getInactiveThreads`), `src/lib/action.ts`.
4. **Mutation** — For each thread, read its live lock state (`isThreadLocked`) and skip it if it is already locked, because the search index can lag behind; otherwise post the closing comment, then lock with the configured reason. In dry run, log `[DRY RUN]` lines instead. Modules: `src/lib/action.ts`, `src/lib/utility.ts`.
5. **Output** — A summary log of locked, total, and failed threads, and `core.setOutput('result', failureCount === 0)`. Dry run sets `result` to `true`. Module: `src/lib/action.ts`.

The action keeps no state of its own; GitHub owns every thread, comment, and lock.

### Error Strategy

| Layer                                          | Strategy                                                                                                                                                     |
|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Entry point (`run.ts`)                         | try/catch around the whole run; `core.setFailed` with the error message and `result` set to `false`                                                          |
| Input validation                               | Zod `.parse` throws on invalid input; the throw reaches the entry-point catch and fails the run                                                              |
| Search                                         | No local try/catch; search errors propagate to the entry-point catch                                                                                         |
| Per-thread lock-state check, comment, and lock | try/catch per thread; a failure logs a warning, counts as failed, and the loop continues. Any failure ends with `core.setFailed` and `result` set to `false` |
| Dry run                                        | Mutating calls are skipped; `result` is set to `true`                                                                                                        |

## Project Guardrails

### Security, Privacy, and Secrets

- Mask the token with `core.setSecret` before the Configuration log group prints the parsed configuration.
- The token needs write access to issues and pull requests; the repository's own lock-inactive workflow grants exactly `issues: write` and `pull-requests: write`.

### Platform and Domain Rules

- Lock reasons are limited to GitHub's native values: `off-topic`, `resolved`, `spam`, `too heated`.
- The GitHub search API returns at most 1,000 results per query, which is why discovery stops at 10 pages of 100 per thread type.
- The search index can still list a thread as unlocked after it is locked; always check the live lock state before commenting.

### Compatibility

- Consumers run the action on the runtime declared in `action.yml` `runs.using`.
- Local development supports the Node.js versions in the root `package.json` `engines`.

## Testing and Verification

### Test Strategy

- **Action package (`packages/lock-inactive-threads/src/tests/`)** — Schema parsing, defaults, and rejection; `getConfig` from `INPUT_*` variables; search query building, label exclusions, pagination and its 10-page cap, and wrong-type skips; the lock flow (dry run, comment and lock, duplicate skips, already-locked skips, `LOG_OUTPUT` off, partial failures); the run-level error boundary. The coverage minimum lives in `settings.coverage.minimum` in `nova.config.json`.
- **Docs (`apps/docs/src/tests/`)** — Front matter, links, Markdown tables, and terminology.
- **Root (`tests/`)** — Project-contract tests for the root manifest, package scripts, and dotenv files.
- Any change to the lock flow needs a regression test for dry run changing nothing and for failure counting.

### Required Verification

- `npm run check` and `npm run build` from the root.
- After an input change, confirm every copy listed under Manifest and Configuration Rules matches.

## Documentation and Ownership

### Documentation Structure

- **Docs site:** `apps/docs/` (Docusaurus with the Nova preset), deployed to GitHub Pages at https://mrjackyliang.github.io/lock-inactive-threads/. It owns the overview, getting-started usage, the input, output, and terminology reference, and the blog.
- **READMEs:** the root and package `README.md` files are Nova-generated (`nova generate must-haves read-me`) and point to the docs site.

### Ownership and Maintenance

- **Nova-generated:** `CLAUDE.md`, `AGENTS.md`, `conventions/`, `.github/workflows/`, `.github/ISSUE_TEMPLATE/`, `.gitignore`, both `README.md` files, both `.env.sample` files, and `packages/lock-inactive-threads/CHANGELOG.md`.
- **Edited directly:** `action.yml` (except the identity fields the recipe syncs), source, tests, docs content, and `nova.config.json`.
- **Build output:** the package `build/` (ncc bundle) and the root `build/` (assembled documentation artifact) are gitignored.

## Publishing and Deployment

### Release Process

- Publishing a GitHub Release (a user decision) runs the publish workflow, which checks and builds the project, pushes `action.yml` and the bundle to the `releases` branch, force-moves the release tag to that commit, and moves the floating major tag unless the release is a prerelease. It also deploys the docs to GitHub Pages.
- The workflow rejects a version that is already on the `releases` branch; the existing release must be deleted first.
- A manual run of the publish workflow with dry run off is not supported for the action target.

### CI/CD Workflows

All workflows are generated by Nova from `workflows` in `nova.config.json`.

| Workflow file                                                         | Trigger                                        | What it does                                                                                                   |
|-----------------------------------------------------------------------|------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `.github/workflows/nova-publish-project.yml`                          | Release published; manual (dry run by default) | Check, build, and publish the action bundle to the `releases` branch and tags; deploy the docs to GitHub Pages |
| `.github/workflows/nova-lock-inactive-issues-lock-inactive.yml`       | Weekly schedule; manual                        | Run this action (`@v1`) against this repository                                                                |
| `.github/workflows/nova-check-sponsor-gated-issues-sponsor-check.yml` | Issue and issue-comment events                 | Run `mrjackyliang/sponsor-gated-support` on new issues and comments                                            |

### Environments

| Environment                | URL / Identifier                                      | Purpose                                                     |
|----------------------------|-------------------------------------------------------|-------------------------------------------------------------|
| `releases` branch and tags | `mrjackyliang/lock-inactive-threads@<tag>`            | Distribution channel referenced in consumers' `uses:` steps |
| GitHub Pages               | https://mrjackyliang.github.io/lock-inactive-threads/ | Documentation site                                          |

## Additional Project Rules

<!--
Place genuinely repository-specific enforceable rules here under descriptive third-level headings.
Do not create additional second-level sections. Prefer a canonical section above whenever one fits,
move future intentions to VISION.md, and leave historical context to git and the changelog.
-->
