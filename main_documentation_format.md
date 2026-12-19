The format matters less than having a fixed set of document types, each with its own template and a set place in the repo. Most of your inconsistency comes from writing everything as one general "documentation" bucket. Once each kind of doc has a defined shape, you can start writing straight away instead of deciding the format every time.

## Organising principles

1. **Keep docs next to the code (docs-as-code).** Write Markdown in a `docs/` folder in the same repo, commit it with the code it describes, and review it in the same PR. If the docs live somewhere separate, they go stale.
2. **Match each doc to what the reader needs.** This idea comes from the Diátaxis framework, which is worth reading:
   - *Learning* → tutorial / setup guide
   - *Doing a task* → how-to / runbook
   - *Looking something up* → reference (API, config, env vars)
   - *Understanding why* → explanation / architecture / decision records

   Most messy docs mix these four in one file. Keep them in separate files.
3. **Link instead of copying.** Each fact should live in one place. The feature doc links to the setup doc and doesn't repeat it.
4. **Draw diagrams as code.** Use Mermaid so diagrams can be diffed and edited, and render on GitHub.
5. **Give every doc a header:** owner, status (draft / active / deprecated) and last reviewed date. Then you can tell when a doc might be out of date.

## Doc types for a full-stack, networking and cloud engineer

| # | Doc type | What it answers | When you write it |
|---|---|---|---|
| 1 | **README** | What is this, how do I run it in 5 min, where's everything else? | Project start |
| 2 | **Setup / Getting Started** | How do I get a working dev environment from zero? | Project start, update when deps change |
| 3 | **Architecture Overview** | What are the components, how do they talk, where does data flow? | Early, then on major changes |
| 4 | **Feature Doc** | What does this feature do, how is it built, what does it touch? | Before/while building a feature |
| 5 | **ADR (Architecture Decision Record)** | *Why* did we choose X over Y? | Every time you make a non-obvious choice |
| 6 | **Infrastructure & Network** | What cloud resources exist, VPCs, subnets, ports, DNS, IAM, how it's provisioned | When infra is created/changed |
| 7 | **Config & Env Reference** | Every env var/secret, what it does, where it's set | Ongoing |
| 8 | **API Reference** | Endpoints, payloads, auth, errors (ideally generated from OpenAPI) | Ongoing / auto-generated |
| 9 | **Data Model** | Tables/collections, relations, migration notes | When schema changes |
| 10 | **Runbook** | How do I deploy, roll back, rotate a cert, restore a backup? | Whenever you do an ops task the second time |
| 11 | **Troubleshooting / Known Issues** | "Error X means Y, fix with Z" | Every time you burn >30 min on a bug |
| 12 | **Postmortem** | What broke in prod, why, what we changed | After incidents |
| 13 | **CHANGELOG** | What changed in each release | Each release |

Three of these you didn't mention are the most valuable. **ADRs** stop you from forgetting why you made a choice six months later. **Runbooks** keep you calm at 2 a.m. **The troubleshooting log** saves you from re-debugging the same networking problem.

## Folder structure

```
repo/
├── README.md
├── CHANGELOG.md
└── docs/
    ├── index.md                 # table of contents linking everything
    ├── setup.md
    ├── architecture/
    │   ├── overview.md
    │   └── data-model.md
    ├── features/
    │   └── user-auth.md
    ├── decisions/
    │   ├── 0001-use-postgres.md
    │   └── 0002-jwt-over-sessions.md
    ├── infrastructure/
    │   ├── cloud-resources.md
    │   ├── networking.md
    │   └── environments.md      # dev / staging / prod differences
    ├── reference/
    │   ├── config.md
    │   └── api.md
    ├── runbooks/
    │   ├── deploy.md
    │   └── rollback.md
    ├── troubleshooting.md
    └── postmortems/
        └── 2026-12-01-db-outage.md
```

## Templates for the two you asked about

**Setup template**

```markdown
# Setup
> Owner: | Status: | Last reviewed: YYYY-MM-DD

## Overview
One paragraph: what you'll have running at the end.

## Tech Stack
| Layer | Tech | Version | Notes |
|---|---|---|---|
| Frontend | | | |
| Backend | | | |
| Database | | | |
| Infra / Cloud | | | |
| Tooling | | | |

## Prerequisites
- Tools + exact versions (node 22.x, docker 27+, terraform 1.9...)
- Accounts / access needed (cloud IAM role, VPN, repo access)

## Steps
1. Clone & install
2. Configure env (link to reference/config.md, don't duplicate)
3. Start dependencies (DB, cache, docker compose)
4. Run migrations / seed
5. Start the app

## Verify It Works
Concrete check: "Open http://localhost:3000, you should see X" / health endpoint / test command.

## Common Problems
| Symptom | Cause | Fix |
|---|---|---|
```

**Feature template**

```markdown
# Feature: <Name>
> Owner: | Status: Draft / In progress / Shipped / Deprecated | Last reviewed:

## Summary
What it does and why it exists (the problem it solves), 2–4 sentences.

## Scope
- In scope:
- Out of scope:

## Tech Stack Used
Only what's specific to this feature (libraries, services, queues, cloud resources).

## Design
- Flow diagram (Mermaid sequence/flowchart)
- Key components / files / modules touched
- Data model changes (link to data-model.md)
- API changes (endpoints added/changed)
- Infra / network changes (new ports, security groups, DNS, IAM)

## Implementation Steps
Ordered steps as built, enough that someone could rebuild or debug it.

## Dependencies & Links
- Depends on: (features, services, external APIs)
- Used by: (features that depend on this one)
- Related ADRs: 0002-jwt-over-sessions

## Config
New env vars / feature flags (and add them to reference/config.md).

## Testing
How it's tested; how to test manually.

## Security & Edge Cases
Auth, validation, rate limits, failure modes, what happens if a dependency is down.

## Open Questions / Future Work
```

**ADR template** (keep it short):

```markdown
# ADR-0002: <Decision title>
Date: | Status: Proposed / Accepted / Superseded by ADR-00XX

## Context
What situation forced a decision.
## Options Considered
A, B, C with pros/cons.
## Decision
What we chose.
## Consequences
What gets easier, what gets harder, what we're now committed to.
```

**Runbook template:** purpose → when to use it → prerequisites/access → exact commands → how to verify → how to roll back → who or what to escalate to.

## How to roll this out

1. **Start with five types:** README, Setup, Feature, ADR and Troubleshooting. Add the rest when you actually need them, so the system doesn't become a chore.
2. **Make docs part of "done."** A feature isn't finished until its feature doc and any ADR are merged. Add a checklist line to your PR template.
3. **Keep templates in one place.** Store them in a `docs-templates` repo or a GitHub template repo and copy them into each new project.
4. **Write a doc the second time you do something.** The first time you're still learning; the second time is when you'll want the runbook.
5. **Keep a personal engineering notebook separate from project docs.** Since you work across many areas, keep cross-project knowledge in one place of your own (for example "nginx reverse proxy + TLS setup" or "VPC peering gotchas"), organised by topic. Project docs describe *this system*; your notebook builds up what *you* know.
6. **Review every quarter.** Skim the "last reviewed" dates, then update or deprecate stale docs. A wrong doc is worse than a missing one.

I can turn this into a ready-to-use template pack, either as a doc you keep or as the actual `docs/` folder with every template filled in so you can copy it into your repos.
