# Agents and Skills

Principle: an agent is a *role* with a clear responsibility and output. A skill is a *repeatable instruction set* that agents load. Only seven agents and a small set of skills, each created **when first needed** (listed by the day it is first used).

## Agents
| Agent | Responsibility | Phases | Outputs |
|---|---|---|---|
| Product Manager | Scope, priorities, MVP cuts, roadmap | 1, 2 | intent, PRD |
| Business Analyst | Requirements, stories, rules, data entities | 1, 2 | SRS, stories, rules |
| Software Architect | Technology decisions (ADRs), schema, API, diagrams | 3 | architecture, schema, API spec |
| Frontend Developer | UI components, screens, state, accessibility | 3, 4 | React code, component docs |
| Backend Developer | API, DB migrations, business logic, AI tools | 4 | Node code, migrations |
| QA Engineer | Test plan, cases, automation, bug reports | 5 (and review every day) | test suites and reports |
| DevOps | CI/CD, environments, logging, deployment | 6 (CI from Day 6) | pipelines, guides |

In practice I play these roles in sequence in one conversation. Parallel subagents are used only for independent work, such as a QA review of a spec while I write the next doc.

## Skills (planned, created when first needed)
| Skill | First needed | Purpose |
|---|---|---|
| `spec-writing` | Day 2 | Templates and ID conventions (FR-, NFR-, BR-, US-), Given/When/Then format, traceability |
| `inventory-ledger-rules` | Day 4 | The invariants (append-only ledger, no stock change without a movement, no negative stock, receipts move stock) that every backend change must respect, plus a checklist |
| `api-module-pattern` | Day 6 | Standard structure for a backend module (route, validation, service, repository, tests, error format) |
| `ui-module-pattern` | Day 6 | Standard structure for a frontend feature (table, filters, form, empty, loading and error states, a11y checklist) |
| `qa-review` | Day 16 | Test-case design and bug-report templates, with focus on inventory consistency |
| `docs-sync` | Day 6 | End-of-day checklist: update progress tracker, changelog, and docs affected by the code |

No skill for DevOps or AI integration until repeated work justifies one.

## Working rules for all agents
1. Read the approved spec before coding. If the spec is silent, record an assumption rather than inventing a requirement.
2. Confirmed requirements and proposed features are labelled separately.
3. No placeholder UI. No dependency without a written reason.
4. Never mark a task done without a created and validated deliverable.
5. End each day by updating [PROGRESS.md](../PROGRESS.md) and adding a daily log.
