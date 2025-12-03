# Jira + Claude Code + GitHub Integration — Brainstorming Session

**Date:** 2025-12-03
**Status:** Design Complete

## Purpose

Demonstrate how a software product company can integrate Jira, Claude Code, and GitHub to accelerate product, developer, and QA teams.

## Context

- **Audience:** Engineering leaders at a Java shop
- **Use case:** Training engagement next month
- **Goal:** Show how to integrate Generative AI Coding solutions into their development process

## Decisions Made

### 1. Project Type
**Training demo with real utility** — Between a POC and an internal tool. Needs to be impressive and understandable, not necessarily production-ready.

### 2. Human-in-the-Loop Model
**Continuous steering** — Humans can intervene at multiple checkpoints:
- After investigation
- After recommendations
- Before implementation

This is not a fully autonomous system. Humans review, trigger, and steer the AI at each phase.

### 3. Jira Trigger Mechanism
**Label/tag additions** — Explicit labels like `ai-investigate` or `ai-implement` trigger AI workflows. This makes intent obvious and is great for training purposes.

### 4. AI Capabilities (All in scope)
1. **Investigation & root cause** — AI reads the ticket, explores codebase, identifies likely cause
2. **Impact analysis** — AI identifies what files/tests/features would be affected
3. **Recommendations** — AI suggests approaches without writing code
4. **Bug fixes** — AI writes code to fix defects (with human approval)
5. **Feature implementation** — AI implements features from requirements (with human approval)

### 5. Tech Stack
- **Jira:** Cloud
- **GitHub:** GitHub.com
- **CI/CD:** Open (GitHub Actions suggested as natural fit)
- **Demo repo:** https://github.com/ronstarling9/recipe-api
- **Orchestrator repo:** https://github.com/ronstarling9/alm-orchestrator

### 6. Orchestrator Location
**Ubuntu Linux server with polling** — The server can make outbound HTTP connections but cannot receive incoming connections. This rules out webhook-based approaches (GitHub Actions triggered by Jira, cloud listeners).

Constraints:
- No incoming HTTP allowed
- Outbound connections to Jira API, GitHub API work fine

### 7. Orchestrator Tool
**Custom Python script** — Considered n8n but rejected because it requires a web UI (port 5678) which conflicts with the no-incoming-HTTP constraint.

Why Python:
- Clean Jira/GitHub API libraries (`jira`, `PyGithub`)
- Easy subprocess handling for Claude Code CLI
- Readable for training; attendees likely know it

### 8. Script Execution Model
**Long-running daemon** — Runs continuously, polls Jira every N seconds. Simple `while True` loop with sleep.

Why daemon over cron or manual:
- Easy to start/stop during training
- Can show live logs as it detects tickets
- Attendees watch labels get picked up in real-time
- Can Ctrl+C to pause and explain

### 9. Label-to-Action Mapping
**One label per capability** — Explicit labels are educational and make each AI action a teaching moment.

| Label | Action |
|-------|--------|
| `ai-investigate` | Root cause analysis |
| `ai-impact` | Impact analysis |
| `ai-recommend` | Suggest approaches |
| `ai-fix` | Write bug fix code |
| `ai-implement` | Implement feature |
| `ai-code-review` | Trigger code review on PR |
| `ai-security-review` | Trigger security review on PR |

### 10. Reporting Results Back to Jira
**Jira comments only** — All AI output (analysis, recommendations, PR links) posted as comments on the ticket. Simple, everything visible in one place, no custom field setup required.

### 11. Review Pipeline for Code Changes
When AI creates a PR (via `ai-fix` or `ai-implement`):

1. **AI creates PR** → posts link to Jira ticket
2. **Code review** (auto-triggered) → results posted as PR comment
3. **Security review** (auto-triggered) → results posted as PR comment
4. **AI posts "Reviews complete, ready for merge"**
5. **Human merges** the PR manually in GitHub

Developers can also manually trigger reviews on any PR:
- `ai-code-review` label → triggers code review
- `ai-security-review` label → triggers security review

Human remains the final gatekeeper for merging.

**When reviews find issues:**
- High-priority issues → AI auto-fixes, pushes new commits, re-runs review
- Low-priority issues → Reported in PR comment, human decides whether to address
- If AI can't resolve after repeated attempts → falls back to human

### 12. Codebase Interaction
**Fresh clone per task** — Orchestrator clones the repo into a temp directory for each AI task. Claude Code works in isolation with a clean slate. Slower but simpler and eliminates stale state issues.

### 13. Demo Java Application
**Recipe REST API** — Spring Boot app with CRUD endpoints. No frontend, JSON only.

**Entities:**

| Entity | Fields |
|--------|--------|
| `Recipe` | id, title, description, instructions (text), author_id (FK) |
| `Ingredient` | id, recipe_id (FK), name, quantity, unit |
| `Author` | id, name |

**Relationships:** One author per recipe. One recipe has many ingredients.

**Endpoints:** Standard CRUD for each entity:
- `GET/POST /recipes`, `GET/PUT/DELETE /recipes/{id}`
- `GET/POST /authors`, `GET/PUT/DELETE /authors/{id}`
- `GET/POST /recipes/{id}/ingredients`, `GET/PUT/DELETE /recipes/{id}/ingredients/{id}`

**Database:** H2 in-memory. Resets on restart.

**Sample data:** 20 real recipes loaded at startup:
- Modern desserts: Pavlova, Apple Pie, Chocolate Cake, Lemon Tart, Cheesecake
- Eliza Acton classics: Suet Pudding, Plum Pudding, Baked Apple Pudding, Raisin Pudding, Bread Pudding
- Escoffier classics: Crêpes Suzette, Pêche Melba, Crème Brûlée, Soufflé, Baba au Rhum
- Savory dishes: Beef Bourguignon, Consommé, Blanquette de Veau, Roast Chicken, Sauce Béchamel

**Seeded issues for demos:**

| Type | Issue | Demo labels |
|------|-------|-------------|
| Bug | Deleting author leaves orphaned recipes | `ai-investigate`, `ai-fix` |
| Validation gap | Ingredient quantity accepts negative values | `ai-investigate`, `ai-impact`, `ai-fix` |

### 14. Authentication
**Environment variables** — Store Jira API token, GitHub token, and Anthropic API key in `.env` file or shell exports. Simple and widely understood. Note: be careful not to expose during live demos.

### 15. Polling Interval
**Configurable** — Default 30 seconds, adjustable via environment variable. Can shorten to 10 seconds for live demos to show faster feedback loops.

### 16. Non-Code AI Actions Workflow
**Independent actions** — Each label triggers its own standalone analysis. User can add any label in any order.

| Label | Purpose | Output |
|-------|---------|--------|
| `ai-investigate` | Root cause analysis — *"Why is this happening?"* | Traces issue through codebase, identifies cause |
| `ai-impact` | Impact analysis — *"What would be affected?"* | Lists files, tests, features that depend on the area |
| `ai-recommend` | Suggest approaches — *"How should we fix/build this?"* | Proposes 2-3 options with trade-offs |

Flow: `Label added → Clone repo → Claude Code analyzes → Post findings as Jira comment → Done`

No PRs, no reviews, no approvals. Just information delivery.

## Architecture Sketch

```
┌─────────────┐                      ┌──────────────────────────┐
│   Jira      │ ◄── polls via API ── │  Ubuntu Server           │
│   Cloud     │                      │  (Python daemon)         │
└─────────────┘                      └────────────┬─────────────┘
                                                  │
                                     runs Claude Code CLI
                                                  │
                    ┌─────────────────────────────┼─────────────────────────┐
                    ▼                             ▼                         ▼
             ┌────────────┐              ┌────────────┐              ┌────────────┐
             │ GitHub API │              │ Codebase   │              │ Jira API   │
             │ (PRs)      │              │ (local)    │              │ (comments) │
             └────────────┘              └────────────┘              └────────────┘
```

All connections are outbound from the Ubuntu server.

## Next Steps

### Completed Design Decisions
1. ~~Decide where the orchestrator runs~~ ✓ Ubuntu server with polling
2. ~~Choose orchestrator tool~~ ✓ Custom Python script
3. ~~Define execution model~~ ✓ Long-running daemon
4. ~~Decide on label-to-action mapping~~ ✓ One label per capability
5. ~~Define the workflow for each AI capability~~ ✓ See sections 11, 16
6. ~~Design the checkpoint/approval UX~~ ✓ Auto-review pipeline, human merges
7. ~~Choose or create a demo Java application~~ ✓ Simple Spring Boot REST API
8. ~~Define how results get reported back to Jira~~ ✓ Comments only
9. ~~Address authentication and security~~ ✓ Environment variables

### Implementation Tasks
1. Create the Spring Boot demo application (Todo or Book catalog API)
2. Build the Python orchestrator daemon
3. Implement label detection and routing logic
4. Integrate Claude Code CLI invocation
5. Implement Jira comment posting
6. Implement GitHub PR creation
7. Build code review and security review agents
8. Test end-to-end with sample tickets
9. Prepare training materials and talking points
