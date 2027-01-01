# lock-inactive-threads

## 1.0.23 - 2027-01-01

### UPDATED
- Upgrade the Nova CLI and Docusaurus Preset Nova to 0.71.1.

## 1.0.22 - 2026-12-26

### UPDATED
- Documentation footer legal links and the cookie window now point to the project-specific Terms of Use and Privacy Policy pages.

### FIXED
- Documentation footer layout and link rendering via Docusaurus Preset Nova 0.70.2.

### ADDED
- Project-specific Terms of Use (/terms/) and Privacy Policy (/privacy/) addendum pages on the documentation site, with /website-privacy/ redirecting to /privacy/.

## 1.0.21 - 2026-12-22

### UPDATED
- Nova 0.70.0 and Docusaurus Preset Nova 0.70.0, which self-host the documentation fonts, fix actionlint errors in the generated GitHub workflows, and stop the sponsor check workflow early when its personal access token is not set.
- Tests now run once per check through `check:coverage`, and the project root and documentation site also report coverage.

### ADDED
- The documentation site's cookie window now links to a Website Privacy Addendum.
- Contributor conventions for Gemini through a new `GEMINI.md` file.

## 1.0.20 - 2026-12-17

### UPDATED
- PayPal donation links in funding configuration, README files, and Nova configuration now point to https://liang.casa/paypal.
- Nova 0.66.0 and @cbnventures/docusaurus-preset-nova 0.66.0, adding automatic embedded privacy policy pass-through support for CookieGate v2.0.0+.

## 1.0.19 - 2026-12-16

### UPDATED
- Nova 0.65.0 and Docusaurus Preset Nova 0.65.0, which refresh the repository's Docker conventions.

### ADDED
- The documentation site now shows a CookieGate cookie consent banner.

## 1.0.18 - 2026-12-12

### UPDATED
- Nova 0.62.1 and Docusaurus Preset Nova 0.62.1, splitting GitHub Pages publish jobs, raising publish workflow timeouts to 60 minutes, and refreshing documentation conventions.
- Dependency pins for zod (4.6.7) and glob (15.0.3) to address security advisories.

## 1.0.17 - 2026-12-09

### UPDATED
- Nova 0.61.1, which points the support request form at the `SPONSOR_EXEMPT` file and refreshes GitHub workflows, ignore rules, and repository conventions.

## 1.0.16 - 2026-11-27

### UPDATED
- The documentation site now loads Google Analytics and Microsoft Clarity directly instead of through Google Tag Manager and has its own fonts and colors, and the project uses Nova 0.54.0.

## 1.0.15 - 2026-11-21

### UPDATED
- Workspace type-check, test and build scripts, which now follow Nova's current GitHub Action layout and build with the pinned `ncc` from devDependencies.
- Tests now report coverage through a `check:coverage` script, which fails when line, function, branch or statement coverage drops below the project minimum, and the README badges now include that coverage.
- GitHub Marketplace description, which now reads "A GitHub Action that locks closed issues and pull requests once they go quiet".
- Nova 0.49.0, which now publishes a coverage badge with the documentation, gives the publish workflow longer step timeouts and pins its checkouts to the release commit.

## 1.0.14 - 2026-11-17

### UPDATED
- Nova is now 0.44.0.

### FIXED
- Threads that GitHub search still lists as unlocked after they were locked are now skipped instead of failing the run.

## 1.0.13 - 2026-11-01

### UPDATED
- Hardened action publishing with artifact boundary checks, sensitive-file rejection, hidden-file preservation, and fail-fast uploads.
- The action toolchain moves to Nova 0.38.0, Node.js 26 is supported, and package orchestration and TypeScript roles are aligned with current Nova defaults.

## 1.0.12 - 2026-10-18

### UPDATED
- Nova and Docusaurus Preset Nova are now 0.33.0, including the consolidated Nova ESLint preset entry point.
- Replaced Turborepo orchestration with Nova's workspace runner across local commands and the generated publishing workflow.
- Migrated generated ignore settings to Nova's managed multi-file ignore configuration.
- Moved the action's source-mode local runner under the structured development command group.

## 1.0.11 - 2026-10-12

### UPDATED
- Nova and Docusaurus Preset Nova are now 0.30.1.
- Adopted role-based TypeScript preset layers.
- Standardized root-owned tests under the shared project layout.

### FIXED
- Regenerated the action publishing workflow so every published version receives its own releases-branch commit even when bundled runtime bytes are unchanged.

## 1.0.10 - 2026-10-11

### UPDATED
- Nova is now 0.29.0 across the project, action package, and docs, plus the Docusaurus preset at 0.29.0 in docs.
- Completed JavaScript, TypeScript, browser, Node.js, and Docusaurus preset coverage, and consolidated custom Nova lint rules into the shared rule bundle while preserving workspace-specific overrides.
- Declared the root workspace as ESM and expanded Vitest configuration and setup type-check coverage.
- Recorded README badge and Node.js bug-report settings explicitly in Nova configuration.

## 1.0.9 - 2026-10-03

### UPDATED
- Nova and its Docusaurus preset are now 0.28.0, including the runtime-only Vitest resolution fix.
- Assigned explicit child environments to development, production, build, and deployment script groups.

## 1.0.8 - 2026-09-23

### UPDATED
- Nova and its Docusaurus preset are now 0.27.3.

### FIXED
- Validated GitHub Search result types and deduplicated thread numbers before mutation, preventing mismatched issue and pull request results from being processed twice.

## 1.0.7 - 2026-09-18

### UPDATED
- Nova and its Docusaurus preset are now 0.27.2.

### FIXED
- Removed a redundant CommonJS export condition from the ESM package manifest so its entry point stays unambiguous.

## 1.0.6 - 2026-09-16

### UPDATED
- Nova and its Docusaurus preset are now 0.27.1, and the publish workflow is regenerated to use Node 24-ready build attestation and Corepack-managed npm.

## 1.0.5 - 2026-09-16

### UPDATED
- Nova and its Docusaurus preset move to 0.27.0, TypeScript to 6.0.3, Vitest to 4.1.11, Zod to 4.4.3, and related dependencies; adapted inactivity-day coercion to Zod 4.
- Disabled Turbo caching for build and check tasks so repository commands no longer accumulate persistent Turbo cache artifacts.
- Renamed the action and docs Vitest configuration files from .ts to .mts, updated their references, and retained the docs @site alias.
- Added daily and weekly workflow tabs to the usage guide and aligned the repository's generated inactivity maintenance workflow with the weekly schedule.
- Declared reviewed root dependency install scripts as denied so clean npm installs have an explicit trust policy.
- Normalized the package author URL to the canonical trailing-slash form.

## 1.0.4 - 2026-08-21

### FIXED
- Updated the GitHub Action runtime from Node 22 to Node 24 to resolve the GitHub Actions runner deprecation of the node22 runtime.

## 1.0.3 - 2026-08-20

### UPDATED
- The project homepage URL points to the documentation site, and a logo URL is included for README branding.

## 1.0.2 - 2026-08-20

### UPDATED
- The @cbnventures/nova package is now 0.25.2 and @cbnventures/docusaurus-preset-nova is now 0.25.2.
- Regenerated CI workflows with the updated Nova GitHub Action publish template.
- Tightened the root webpack version override to >=5.95.0 <5.106.0 to prevent the Docusaurus 3.10 Progress Plugin incompatibility with webpack 5.106.0 and later.

### REMOVED
- Stale npm-run-all and rimraf dev dependencies that were replaced by Nova internal tooling during the monorepo migration are gone.
- The stale root CHANGELOG.md leftover from the pre-monorepo layout is gone, and its v1.0.0 entry is merged into the package-level changelog.

## 1.0.1 - 2026-08-20

### UPDATED
- Restructured the repository into a Turborepo and npm-workspaces monorepo governed by a new nova.config.json, moving the action into packages/lock-inactive-threads with its own package.json and TypeScript project references, migrating from .eslintrc.json to flat ESLint config, and regenerating the root README and LICENSE.
- The @cbnventures/nova package is now 0.25.1 and @cbnventures/docusaurus-preset-nova is now 0.25.1.
- Added Vitest project config for the relocated package, registered Nova dotenv and type-declaration self-check test suites, and typed the existing schema and utility test results with named .d.ts aliases.
- Rewrote the action source and type declarations to follow Nova TypeScript conventions: bracket-notation property access, explicit variable types backed by per-symbol named .d.ts aliases, relative imports instead of @/ path aliases, explicit return statements, and hierarchy-based JSDoc headers. The locking pipeline now catches per-thread errors individually so a single failure no longer aborts the entire run; threads that fail to comment or lock are counted and reported via core.warning, and core.setFailed fires with the failure tally when any thread fails.
- Adopted the Nova GitHub generator for CI workflows (scheduled inactive-thread locking, sponsor-gated issue checks, and release publishing for both the action and docs site), issue templates, and funding configuration.
- Replaced placeholder branding with a full icon set for the documentation site: favicons, apple-touch-icon, web app manifest icons, the logo, and the social share thumbnail.

### FIXED
- The excludeLabels parser now filters empty strings that resulted from consecutive commas in the EXCLUDE_LABELS input, preventing blank label exclusions from being interpolated into the GitHub search query.
- The action.yml EXCLUDE_LABELS description reads "comma-delimited" instead of the typo "comma de-limited".

### ADDED
- Nova AI agent convention scaffolding (AGENTS.md, CLAUDE.md, PROJECT_RULES.md, VISION.md) along with per-language coding convention references covering TypeScript, Python, Swift, Kotlin, Java, C#, PHP, Shell, Docker, CSS, and documentation.
- A new Docusaurus documentation site (apps/docs) with a landing page, overview, usage guide, inputs/outputs reference, and terminology glossary, plus content self-check tests for frontmatter, links, markdown tables, and terminology; the README now links to it as the primary documentation source.
- Adopted Nova must-haves generators for .env.sample (root and package-scoped), .editorconfig, and .gitignore, replacing hand-maintained versions with regeneratable equivalents.

## 1.0.0 - 2026-03-10

### ADDED
- GitHub Action to lock inactive issues and pull requests after configurable days of inactivity.
- Separate configuration for issues and pull requests (comment, inactive days, lock reason).
- Label exclusion support via comma-delimited `EXCLUDE_LABELS` input.
- Dry-run mode to preview what would be locked without making changes.
- Detailed logging with `LOG_OUTPUT` toggle.
- GitHub search API integration with pagination (up to 1,000 threads per type).
- Zod schema validation for all action inputs.
