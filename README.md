# Coding Team Skill

One-click deployment of a full AI coding team on [OpenClaw](https://github.com/openclaw/openclaw).

## What It Does

Deploys a complete multi-agent development team with a single command:

- **PM Agent** — Talks to users, writes PRDs, manages project scope
- **Orchestrator Agent** — Breaks down tasks, spawns coding LLMs, monitors progress, records bugs
- **Research Agent** _(optional)_ — Searches the web, reports structured findings

### ACP Roles (spawned on-demand by Orchestrator)

| Role | Purpose |
|------|---------|
| Architect | Tech architecture, API contracts, data structures |
| Frontend | Frontend code (SwiftUI, React, etc.) |
| Backend | Backend code (APIs, DB, Edge Functions) |
| Reviewer | Code review |
| QC + DevOps | Tests, deployment |
| UI/UX | UI spec design |
| Docs | Documentation |

## Features

- **Fully configurable** — Choose models for every role, pick agent names, set project paths
- **Standardized project structure** — `docs/`, `src/`, `bugs/` with role-specific spec files
- **Smart context passing** — ACP agents read files from disk instead of receiving pasted content
- **Bug evolution** — Per-role bug logs with lessons learned, automatically fed to future spawns
- **Channel binding** — Optional Discord or Telegram integration for the PM agent

## Installation

```bash
# Copy to your OpenClaw skills directory
cp -r coding-team-skill ~/.agents/skills/coding-team

# Or symlink
ln -s /path/to/coding-team-skill ~/.agents/skills/coding-team
```

## Usage

Tell your OpenClaw agent:

> "Deploy a coding team" or "Set up a dev team"

The skill will walk you through configuration and set everything up.

## Architecture

```
User ↔ PM Agent ↔ Orchestrator Agent ↔ ACP Coding LLMs
                        ↕
                 Research Agent (optional)
```

### Communication Flow

1. User talks to PM in plain language
2. PM writes PRD → spawns Orchestrator
3. Orchestrator reads PRD → spawns Architect → splits specs into per-role docs
4. Orchestrator spawns Frontend + Backend in parallel (each reads only their own spec)
5. Reviewer → QC → Docs → Report back to PM → PM relays to User

### Project Structure

```
project/
├── docs/
│   ├── prd.md                 # PM output
│   ├── architecture-spec.md   # Architect output
│   ├── api-contract.md        # Shared between frontend & backend
│   ├── frontend-spec.md       # Frontend-specific
│   ├── backend-spec.md        # Backend-specific
│   ├── ui-spec.md             # UI/UX spec
│   └── test-plan.md           # QC spec
├── src/
└── bugs/
    ├── frontend-bugs.md
    └── backend-bugs.md
```

## File Structure

```
coding-team-skill/
├── SKILL.md                           # Main skill file
├── README.md
└── references/
    ├── pm-templates.md                # PM workspace file templates
    ├── orchestrator-templates.md      # Orchestrator workspace file templates
    └── research-templates.md          # Research agent templates
```

## License

MIT
