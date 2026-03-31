# Copilot Instructions — Les Schwab SFCC Repository

## Quick Routing

| Trigger | Action |
|---------|--------|
| Complex `LSTAUG-####` ticket (multi-file, ambiguous) | Route to **@worky** conductor (`.github/agents/worky.md`) — uses subagents |
| Simple `LSTAUG-####` ticket (1-3 files, clear scope) | Route to **@easy** agent (`.github/agents/easy.md`) — single pass, no subagents |
| Error-log-analysis issue (automated) | **@loggy** agent (`.github/agents/loggy.md`) — GitHub-invoked only, not user-invocable |
| Bug report, defect, or "debug this" | Route to **@fixy** conductor (`.github/agents/fixy.md`) — uses subagents |
| QA tasks, test cases, bug reports, Playwright tests | Route to **@qa-agent** agent (`.github/agents/draft/qa-agent.md`) — draft |
| "Cover {URL}" — Playwright E2E tests for a page | Route to **@checky** conductor (`.github/agents/checky.md`) — uses subagents |
| ESLint scan/fix needed | `eslint-fix` skill auto-activates |
| Commit, branch, or push | `git-commit` skill auto-activates |
| Create a PR | `pr-creation` skill auto-activates (Configuration notes updated automatically after PR creation) |
| "Update JIRA Configuration notes" manually | `jira-config-notes` skill manually invoked |
| Code review request | `code-review` skill auto-activates |
| Build an SFCC job | `sfcc-job-build` skill auto-activates |
| JIRA ticket retrieval | `jira-operations` skill auto-activates |
| JIRA transition, worklog, sprint management | `jira-operations` skill auto-activates |
| Accessibility audit | `a11y-audit` skill auto-activates |
| Confluence documentation | `confluence-docs` skill auto-activates |
| Read Confluence page URL | `confluence-read` skill auto-activates |
| SFCC API class lookup | `sfcc-api-classes` skill auto-activates |
| Debug/diagnose SFCC issue | `systematic-debugging` skill auto-activates |
| Execute script on SFCC sandbox or retrieve logs | `sfcc-tools` skill auto-activates |
| Implement CacheMgr regions or cache patterns | `b2c-custom-caches` skill auto-activates |
| Building a Business Manager extension cartridge | `b2c-bm-extensions` skill auto-activates |
| Creating a new skill for the AI ecosystem | `skill-creator` skill auto-activates |
| jQuery migration | `jquery-migrate` prompt (manual invocation) |
| Session retrospective | `summary-retrospect` prompt (manual invocation) |

## Repository Overview

- **Platform:** Salesforce Commerce Cloud (SFCC) / Demandware B2C Commerce
- **Architecture:** Cartridge-based modular system on SFRA
- **Languages:** JavaScript (ES5/CommonJS backend, ES6+ client), ISML templates, JSON, SCSS
- **Size:** ~20 cartridges with extensive customizations
- **Runtime:** SFCC server-side JavaScript (Rhino-based)

## Critical SFCC Constraints

- **Always use `var`** — never `let`/`const` on SFCC backend (client-side only)
- **Use `require()` only** — never `importScript()` or `importPackage()` (deprecated)
- **Avoid global require** — place `require()` inside functions (except `dw/*` system modules and middleware)
- **Module paths:** `dw/*` for SFCC APIs, `*/cartridge/*` for cross-cartridge, `~/` for same cartridge
- **JSDoc required** — use JSDoc for types, not DW-style syntax (`var x : Product`)
- **`module.superModule`** — finds same filename in the next cartridge in path order
- **`Transaction.wrap()`** — required for all data modifications

**SFCC Global Variables (platform-provided, NOT undefined):**
`empty`, `request`, `response`, `session`, `customer`, `globalThis`

## Cartridge Path Order

From `dw.json` — left overrides right:
```
int_appointment_plus : int_marketing_cloud : cfg_datalayer_les : int_datalayer : int_feeds :
int_ridestyler : app_les_custom : app_mazama : int_monitoring : bc_bazaarvoice : int_bazaarvoice :
bc_job_components : app_les_sfra : int_cybersource_sfra_custom : int_cybersource_sfra :
app_pagedesigner : int_gtm : app_storefront_base
```

**Key cartridges:**
- `app_les_custom` / `app_les_sfra` — Les Schwab customizations and business logic
- `app_storefront_base` — Base SFRA (never edit directly)
- `int_*` — Integration cartridges (Cybersource, GTM, Marketing Cloud, etc.)
- `bc_*` — Business components (Bazaarvoice, jobs)

**Cartridge selection rules:**
- Customizations → `app_les_custom/` or `app_les_sfra/`
- Overrides → extend with `server.extend(module.superModule)`
- Never edit `app_storefront_base/`

## Project Structure

```
cartridges/*/cartridge/
├── controllers/         # Server module controllers (PascalCase)
├── models/              # Data models
├── scripts/
│   ├── helpers/         # Business logic helpers (camelCase)
│   ├── hooks/           # SFCC system hooks
│   ├── middleware/      # Route middleware
│   ├── services/        # External service integrations
│   └── jobsteps/        # SFCC batch job scripts
├── templates/default/   # ISML templates (lowercase-hyphens)
├── client/default/      # Client-side JS/SCSS
│   ├── js/react/        # React components
│   └── scss/            # Styles (Bootstrap 4.6.2)
├── forms/default/       # Form XML definitions
└── static/default/      # Compiled assets
```

**Key files:**
- `dw.json` — deployment config with cartridge path
- `.eslintrc` — ESLint config (single quotes, 4-space indent, max 120 chars)
- `hooks.json` / `caches.json` — SFCC hook and cache registration
- `steptypes.json` — job step type definitions
- `githooks/pre-commit` — auto-runs ESLint on staged .js files
- `githooks/commit-msg` — validates format `LSTAUG-####:(ADD|FIX|CHANGE): Message`

## Build System

| Command | Purpose |
|---------|---------|
| `npm run sfra:dev` | Development build (Webpack 5) |
| `npm run sfra:watch` | Auto-rebuild on changes |
| `npm run sfra:staging` | Production build |
| `npm run sg:mazama` | Mazama cartridge build |
| `npx eslint "cartridges/**/*.js"` | Lint (no `npm run lint` script) |
| `npx eslint "cartridges/**/*.js" --fix` | Auto-fix lint issues |

## MCP Servers

All use credentials from `dw.json`. See `mcp-servers/README.md` for details.

| Server | Usage |
|--------|-------|
| **JIRA** (`jira-server.js`) | `node mcp-servers/jira-server.js LSTAUG-####` |
| **SFCC Logs** (`sfcc-logs-server.js`) | `get_yesterday_logs({})`, `download_log_file({...})` |
| **Confluence** (`confluence-server.js`) | Create/update pages (HTML format required) |

## Metadata & Configuration

- `site_export/meta/system-object-type-extensions.xml` — site preferences + custom attributes
- `site_export/meta/custom-object-type-extensions.xml` — custom object types
- Site preferences: `Site.getCurrent().getCustomPreferenceValue('prefName')`
- Custom objects: `CustomObjectMgr.getCustomObject(type, key).custom.attr`
- **Never remove preferences without searching codebase for usage**
- Use `_preferences.properties` + `pref.js` module for configuration values

## Testing

- **Unit tests:** `test/unit/` with `proxyquire` and mocks in `test/mocks/`
- **Integration tests:** `test/integration/`
- **Manual:** Sandbox testing + Business Manager error log review

## Customization Layers

### Agents (orchestration — multi-step workflows)

| Agent | File | Purpose |
|-------|------|---------|
| `worky` | `.github/agents/worky.md` | Conductor: feature-researcher → implementer → deliverer (complex tickets) |
| `easy` | `.github/agents/easy.md` | Single-flow implementer (1-3 files, no subagents) |
| `fixy` | `.github/agents/fixy.md` | Conductor: bug-diagnoser → implementer → deliverer (bug fixes) |
| `checky` | `.github/agents/checky.md` | Conductor: page-investigator → test-writer → healer (Playwright E2E tests) |
| `loggy` | `.github/agents/loggy.md` | GitHub-invoked error log fixer — parses issue, implements fixes, creates PR |

### Skills (auto-activated workflows)

| Skill | Directory | Purpose |
|-------|-----------|---------|
| `eslint-fix` | `.github/skills/eslint-fix/` | Scan and fix ESLint violations |
| `git-commit` | `.github/skills/git-commit/` | Stage, commit, push with LSTAUG format |
| `pr-creation` | `.github/skills/pr-creation/` | Create PRs via `gh pr create --body-file` |
| `code-review` | `.github/skills/code-review/` | Review SFCC code changes |
| `sfcc-job-build` | `.github/skills/sfcc-job-build/` | Create SFCC batch jobs (script + steptypes + XML) |
| `jira-operations` | `.github/skills/jira-operations/` | JIRA ticket retrieval, comments, transitions, worklog, sprint management |
| `a11y-audit` | `.github/skills/a11y-audit/` | WCAG 2.2 AA accessibility audit |
| `confluence-docs` | `.github/skills/confluence-docs/` | Create Confluence documentation via MCP |
| `confluence-read` | `.github/skills/confluence-read/` | Read Confluence pages via API (HTML→Markdown) |
| `sfcc-api-classes` | `.github/skills/sfcc-api-classes/` | SFCC Script API reference with 431 class docs |
| `systematic-debugging` | `.github/skills/systematic-debugging/` | 4-phase debugging methodology for SFCC |
| `sfcc-tools` | `.github/skills/sfcc-tools/` | Execute scripts on SFCC sandbox, retrieve/clean logs |
| `b2c-custom-caches` | `.github/skills/b2c-custom-caches/` | CacheMgr regions, read/write/invalidate cache entries, TTL patterns |
| `playwright-cli` | `.github/skills/playwright-cli/` | Browser investigation during bug diagnosis — navigate sandbox, snapshot, screenshot, console errors |
| `b2c-bm-extensions` | `.github/skills/b2c-bm-extensions/` | Build `bm_*` cartridges: menu items, menu actions, dialog actions, form extensions |
| `skill-creator` | `.github/skills/skill-creator/` | Scaffold, validate, and package new skills using init/validate/package scripts |
| `jira-config-notes` | `.github/skills/jira-config-notes/` | Auto-detect SFCC metadata changes, update JIRA Configuration notes field with QA + deployment info |

### Prompts (manual invocation)

| Prompt | File | Purpose |
|--------|------|---------|
| `jquery-migrate` | `.github/prompts/jquery-migrate.prompt.md` | Migrate jQuery to vanilla JS |
| `summary-retrospect` | `.github/prompts/summary-retrospect.prompt.md` | Post-session retrospective analysis |

### Instructions (auto-loaded rules by file pattern)

| Instruction | Applies To | Purpose |
|-------------|-----------|---------|
| `eslint-standards` | `**/*.js` | ESLint rules, code generation template, JSDoc standards |
| `javascript-standards` | `**/*.js` | SSJS standards, ES6+ patterns |
| `prophet-sfcc` | `**` | SFCC platform: APIs, controllers, hooks, forms, services, Page Designer |
| `helper-functions` | `**/*.js` | Reusable helper function inventory |
| `isml-templates` | `**/*.isml` | ISML syntax, security, encoding |
| `accessibility-standards` | `**/*.{html,isml,js,es6}` | WCAG 2.2 AA compliance |
| `react-standards` | `**/*.es6` | React components, hooks, Redux, PropTypes, mounting |
| `component-structure` | `cartridges/**/client/**/js/components/*.js` | Client-side component patterns |
| `css-standards` | `**/*.{css,scss,sass}` | BEM, SCSS, modern CSS |
| `documentation` | `**/*.{js,ds,isml,json}` | Documentation standards |
| `git-workflow` | `**/*` | Git branching, commits, PRs |
| `job` | `**/{jobs,jobsteps}/**` | SFCC job step development |
| `no-unsolicited-actions` | `**/*` | Guard: never commit/push/create Jira/Confluence unless explicitly asked |
| `shared-context` | `.github/agents/**` | Project constants: cartridge path, SFCC constraints, ESLint rules, JIRA server |
| `skill-creation` | `.github/skills/**` | Standards for authoring new skills (description format, structure, token efficiency) |
