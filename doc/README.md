# TOC — Documentation Workspace

Single source of truth for The Occasion Factory docs. **This folder is git-versioned; commit before and after every work session.**

## Ownership map (who writes what)

| Area | Owner | Notes |
|---|---|---|
| `doc/functional-flow/` | **OpenCode (technical session)** | Idea, v1 flow, later backend/frontend flows |
| `doc/tech-decisions/` | **OpenCode (technical session)** | Append-only decision log (`decisions.md`) |
| `doc/backend/`, `doc/frontend/` | **OpenCode (technical session)** | Implementation specs |
| `doc/product/`, `doc/sales/` | **Second harness (product session)** | Product knowledge, sales, network research |
| `doc/agent-logs/` | Both (append-only, own subfolder per agent) | Session logs |

**Rule:** every agent only *writes* the folders it owns; *reading* anything is fine. Notion is a mirror of this folder maintained by the second harness — never edit TOC docs in Notion directly.

## Conventions

- Markdown only. One topic per file.
- `decisions.md` is append-only: new rows at the bottom, never edit old decisions — supersede them with a new row.
- Draft docs start with `> Status: DRAFT for review`.

## Sync with Notion

Maintained by the second harness via Notion MCP: one-way push, folder → Notion, one page per markdown file, keyed by file path. Product/sales folders may flow Notion → folder (owned by that harness).
