---
name: coding-team
description: One-click deployment of a full AI coding team on OpenClaw. Creates PM + Orchestrator agents with workspace files (IDENTITY.md, SOUL.md, AGENTS.md, TOOLS.md, USER.md), optional Research agent, configurable ACP models for Architect/Frontend/Backend/Reviewer/QC/UI-UX/Docs roles, project folder structure, and optional channel binding (Discord/Telegram). Use when setting up a new coding team, deploying a dev team, or bootstrapping a multi-agent development workflow.
---

# Coding Team Deployment

Deploy a complete AI coding team with one command. Creates real OpenClaw agents with all workspace files, project structure, and configuration.

## Step 1: Gather Configuration

Ask the user for the following. Use defaults where noted if user doesn't specify.

### Required
| Parameter | Description |
|-----------|-------------|
| PM agent name | Name for the PM agent (e.g. "asura-pm") |
| PM model | Model for PM agent (e.g. "claude-opus-4-6") |
| Orchestrator agent name | Name for the Orchestrator agent (e.g. "asura-orchestrator") |
| Orchestrator model | Model for Orchestrator agent (e.g. "claude-sonnet-4-6") |
| Project path | Where to store project files (e.g. "/Users/me/Projects") |

### User Profile (for PM's USER.md)
| Parameter | Description |
|-----------|-------------|
| User name | Real name |
| User nickname | What PM should call the user |
| User timezone | e.g. "Asia/Taipei" |
| User language | e.g. "繁體中文（台灣）為主，英文也行" |
| User context | Brief background — what they're building, preferences, pet peeves |

### Optional
| Parameter | Description | Default |
|-----------|-------------|---------|
| Research agent name | Name for research agent | _(none — skip)_ |
| Research model | Model for research agent | claude-sonnet-4-6 |
| Channel binding | Discord channel ID or Telegram chat ID | _(none)_ |
| Channel type | "discord" or "telegram" | _(none)_ |

### ACP Model Configuration
| Role | Default agentId | Default Model |
|------|----------------|---------------|
| Architect | claude | claude-opus-4-6 |
| Frontend | claude | claude-sonnet-4-6 |
| Backend | codex | gpt-5.4 |
| Reviewer | codex | gpt-5.4 |
| QC + DevOps | codex | gpt-5.4-mini |
| Docs | claude | claude-sonnet-4-6 |

UI/UX design uses Stitch skills (`stitch-design`, `design-md`, `enhance-prompt`) instead of ACP spawn. No model configuration needed.

User can override any role's agentId and model.

## Step 2: Create Agent Workspaces

For each agent, create the workspace directory and generate all `.md` files using the templates in `references/`.

### PM Agent
1. Read `references/pm-templates.md`
2. Create workspace at `~/.openclaw/workspace-{{PM_ID}}/`
3. Generate: IDENTITY.md, SOUL.md, AGENTS.md, USER.md, TOOLS.md
4. Replace all `{{PLACEHOLDER}}` values with user config
5. For `{{RESEARCH_SECTION}}` in AGENTS.md:
   - If research agent exists, replace with:
     ```
     Spawn research agent for market/competitor research:
     sessions_spawn({ task: "<research question>", runtime: "subagent", agentId: "{{RESEARCH_ID}}", mode: "run" })
     Review the results before presenting to User.
     ```
   - If no research agent, replace with: `"Search manually using web_search or browser if needed"`

### Orchestrator Agent
1. Read `references/orchestrator-templates.md`
2. Create workspace at `~/.openclaw/workspace-{{ORCHESTRATOR_ID}}/`
3. Generate: IDENTITY.md, SOUL.md, AGENTS.md, TOOLS.md
4. Replace all `{{PLACEHOLDER}}` values with user config (including model table)

### Research Agent (if configured)
1. Read `references/research-templates.md`
2. Create workspace at `~/.openclaw/workspace-{{RESEARCH_ID}}/`
3. Generate: IDENTITY.md, AGENTS.md

## Step 3: Register Agents in OpenClaw

### 3a: Look up config schema first

```
gateway({ action: "config.schema.lookup", path: "agents" })
```

Inspect the schema output to confirm correct field names and structure before patching.

### 3b: Patch config to register agents

Use the schema from 3a to construct the correct config patch. Register all agents in a single patch.

Include for each agent:
- model
- workspace path
- allowedAgents (PM needs to spawn Orchestrator; Orchestrator needs to spawn ACP agents)

**PM allowedAgents:** `["{{ORCHESTRATOR_ID}}"]` (plus `"{{RESEARCH_ID}}"` if configured)

**Orchestrator allowedAgents:** All ACP agentIds used in the model table (e.g. `["claude", "codex", "gemini"]`)

### 3c: Channel binding (if configured)

If user specified a channel, add channel config for the PM agent so it can receive messages from users on that channel.

Look up channel config schema first:
```
gateway({ action: "config.schema.lookup", path: "channels" })
```

Then patch accordingly.

## Step 4: Ensure Project Path Exists

```bash
mkdir -p {{PROJECT_PATH}}
```

Do not create a project subfolder — PM will create it when a new project starts.

## Step 5: Verify & Report

After deployment:
1. Confirm all workspace files were created (`ls` each workspace)
2. Confirm agents are registered (`gateway({ action: "config.get" })` and check agents section)
3. Report summary to user:
   - Agents created (names + models)
   - Workspace paths
   - Project storage path
   - Channel binding status
   - ACP model configuration
   - Spawn permissions (who can spawn whom)
