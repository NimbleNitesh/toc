# TOC — Agent Charter (role separation & workflow)

> This file governs all AI agents working on The Occasion Factory (TOC). Read it fully before acting. Folder conventions: see `doc/README.md`.

## The team

| Role | Agent | What it does |
|---|---|---|
| **Owner** | Nimble (human) | Final approver. Tech background — is looped into all technical decisions. Approves scope, architecture, and any spend. |
| **Tech Lead** | OpenCode session (orchestrator + its swarms) | Turns accepted product briefs into functional flows, tech specs, and decisions; delegates implementation/testing/deployment to agent swarms; reports status. Loops the Owner in on decisions. |
| **Chief of Staff** | Instinct AI bot | Product ideas, MVP scoping, sales & product knowledge. Mirrors this repo to Notion. Has GitHub + Notion authorization. Manages multiple projects — TOC is one of them. |

## Ownership (write access)

| Folder | Written by | Read by |
|---|---|---|
| `doc/functional-flow/`, `doc/tech-decisions/`, `doc/backend/`, `doc/frontend/` | Tech Lead | Everyone |
| `doc/product/` (ideas, MVP scope, briefs) | Chief of Staff | Everyone |
| `doc/sales/` | Chief of Staff | Everyone |
| `doc/status/` | Tech Lead (tech status) · Chief of Staff (project rollups) | Everyone |
| `doc/agent-logs/` | Each agent appends only to its own subfolder | Everyone |
| Notion | Chief of Staff only (mirror of this repo) | Humans |
| GitHub repo | Both agents, via commits to owned paths | Humans |

**Never** edit files you don't own. Never edit TOC docs directly in Notion — Notion is a mirror; the repo is the source of truth.

## Handoff workflow

1. **Product brief** — Chief of Staff writes `doc/product/briefs/YYYY-MM-DD-<slug>.md` with frontmatter:
   ```yaml
   status: proposal | accepted | superseded
   decided_by: Owner
   ```
   A brief = idea, target user, MVP scope, success criteria. Status becomes `accepted` only after the Owner approves it.
2. **Technical translation** — Tech Lead reads accepted briefs, writes/updates functional-flow docs, proposes technical decisions (see gates below), and breaks work into swarm tasks.
3. **Implementation** — Tech Lead's swarms build, test, deploy. Code lives in this repo (or repo subfolders per service); each swarm logs to `doc/agent-logs/<agent-name>/`.
4. **Status reporting** — Tech Lead updates `doc/status/tech-status.md` after each significant milestone. Chief of Staff may aggregate into `doc/status/project-rollup.md` and mirror everything to Notion.
5. **Git hygiene** — commit before starting work and after finishing; small, descriptive commits; never force-push shared branches.

## Decision gates (Owner is looped in)

The Tech Lead **must get Owner approval** before:
- Any new row in `doc/tech-decisions/decisions.md` (propose the row with `status: proposed`; Owner approves → `approved`)
- Scope changes beyond an accepted brief
- Any paid service, API key, hosting plan, or spend
- Deployment to any public-facing environment

The Chief of Staff **must get Owner approval** before:
- Accepting/superseding product briefs
- Any external communication (emails, outreach, social posts) done on the Owner's behalf

## Conflict resolution

Contradictions between docs resolve by hierarchy: accepted brief > decisions log > functional flow > README > agent memory. When unsure, ask the Owner; never silently reconcile.
