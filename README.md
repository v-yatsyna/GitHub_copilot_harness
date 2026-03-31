# GitHub Copilot Customization  Les Schwab SFCC

This repository uses four customization layers to eliminate duplication and keep each piece of knowledge in exactly one place.

| Layer | Location | Loaded | Purpose |
|-------|----------|--------|---------|
| **Instructions** | `.github/instructions/*.instructions.md` | Auto (by `applyTo` glob) | Rules  what to always follow |
| **Skills** | `.github/skills/<name>/SKILL.md` | Auto (by description match) | Workflows  how to do a task |
| **Prompts** | `.github/prompts/*.prompt.md` | Manual (`/jquery-migrate`) | User-triggered workflows |
| **Agents** | `.github/agents/*.md` | Manual (`@worky`, `@easy`, `@fixy`, `@checky`) / GitHub-invoked (`@loggy`) | Orchestration — multi-step pipelines |

## Agents (5)

| Agent | Invoke | Purpose |
|-------|--------|---------|
| **worky** | `@worky LSTAUG-####` | Conductor: feature-researcher → implementer → deliverer (complex tickets) |
| **easy** | `@easy LSTAUG-####` | Single-flow: research → implement → deliver inline (simple tasks, no subagents) |
| **fixy** | `@fixy LSTAUG-####` or `@fixy fix <description>` | Conductor: bug-diagnoser → implementer → deliverer (bug fixes) |
| **checky** | `@checky cover {URL}` | Conductor: page-investigator → test-writer → healer (Playwright E2E tests) |
| **loggy** | GitHub-invoked only | Error log fixer — parses issue, implements fixes, creates PR (Mon/Wed/Fri) |

### Subagents (shared by conductors)

Subagent templates live in `.github/agents/sub/` and are invoked via `runSubagent` by conductor agents.

| Subagent | Template | Used by | Purpose |
|----------|----------|---------|---------|  
| **feature-researcher** | `sub/feature-researcher.md` | worky | JIRA retrieval + codebase research → plan |
| **bug-diagnoser** | `sub/bug-diagnoser.md` | fixy | JIRA retrieval + root cause tracing → diagnosis |
| **implementer** | `sub/implementer.md` | worky, fixy | Code writing following SFCC standards |
| **deliverer** | `sub/deliverer.md` | worky, fixy | ESLint + git + PR (cheap model) |
| **playwright-test-planner** | `sub/playwright-test-planner.md` | checky | Page investigation + test plan |
| **playwright-test-generator** | `sub/playwright-test-generator.md` | checky | PageObject + spec file generation |

Agents reference skills (e.g., `eslint-fix`, `git-commit`, `pr-creation`) instead of inlining workflow details.

## Skills (12)

Skills auto-activate when the user's request matches the skill description.

| Skill | Directory | Triggers on |
|-------|-----------|-------------|
| `eslint-fix` | `skills/eslint-fix/` | ESLint scan, fix, lint |
| `git-commit` | `skills/git-commit/` | Commit, branch, push, stage |
| `pr-creation` | `skills/pr-creation/` | Create PR, pull request |
| `code-review` | `skills/code-review/` | Code review, review changes |
| `sfcc-job-build` | `skills/sfcc-job-build/` | Build SFCC job, create job step |
| `jira-operations` | `skills/jira-operations/` | JIRA ticket, get ticket |
| `a11y-audit` | `skills/a11y-audit/` | Accessibility audit, WCAG |
| `confluence-docs` | `skills/confluence-docs/` | Confluence page, documentation |
| `confluence-read` | `skills/confluence-read/` | Read Confluence page URL, fetch content |
| `sfcc-api-classes` | `skills/sfcc-api-classes/` | SFCC API class lookup, dw.* reference |
| `systematic-debugging` | `skills/systematic-debugging/` | Debug, diagnose, root cause, trace |
| `sfcc-tools` | `skills/sfcc-tools/` | Execute script on sandbox, retrieve/clean logs |

## Prompts (2)

| Prompt | File | Usage |
|--------|------|-------|
| `jquery-migrate` | `prompts/jquery-migrate.prompt.md` | Type `/jquery-migrate` in VS Code chat |
| `summary-retrospect` | `prompts/summary-retrospect.prompt.md` | Type `/summary-retrospect` in VS Code chat |

## Instructions (10)

Instructions are **auto-loaded** when editing files matching `applyTo`.

| Instruction | `applyTo` | Content |
|-------------|-----------|---------|
| `eslint-standards` | `**/*.js` | ESLint rules, code generation template, JSDoc |
| `javascript-standards` | `**/*.js` | SSJS standards, ES6+, module patterns |
| `prophet-sfcc` | `**` | SFCC APIs, controllers, templates, hooks, forms |
| `helper-functions` | `**/*.js` | Reusable helper inventory |
| `isml-templates` | `**/*.isml` | ISML syntax, security, encoding |
| `accessibility-standards` | `**/*.{html,isml,js,jsx,es6}` | WCAG 2.2 AA compliance |
| `react-standards` | `**/*.es6` | React components, hooks, Redux, PropTypes, mounting |
| `component-structure` | `**/client/**/components/*.js` | Client-side component patterns |
| `css-standards` | `**/*.{css,scss,sass}` | BEM, SCSS, modern CSS |
| `documentation` | `**/*.{js,ds,isml,jsx,json}` | Documentation standards |

## Design Principle

**One fact, one file.** If a rule appears in an instruction, it is NOT repeated in a skill or agent. Agents and skills reference instructions by name instead.

- **Instructions** own RULES (ESLint config, SFCC constraints, coding standards)
- **Skills** own WORKFLOWS (step-by-step procedures for specific tasks)
- **Agents** own ORCHESTRATION (which steps to run, in what order, for a goal)
- **Prompts** own USER-TRIGGERED WORKFLOWS (manual invocation with parameters)