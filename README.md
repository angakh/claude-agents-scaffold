# AI Agent Pipeline

Reusable AI agent prompts for a 4-agent software development lifecycle pipeline, implemented as [Claude Code](https://docs.anthropic.com/en/docs/claude-code) custom slash commands.

**One command** takes a PRD (Product Requirements Document) and runs it through the entire pipeline — story creation, technical planning, implementation, and code review — hands-off.

## How It Works

The pipeline has 4 agents that run sequentially:

| Step | Agent | What It Does | Output |
|------|-------|-------------|--------|
| 1 | **Product Manager** | Reads your PRD, creates a user story | `docs/stories/<ID>-user-story.md` |
| 2 | **Solutions Architect** | Reads the story, creates a technical plan | `docs/stories/<ID>-technical-implementation-plan.md` |
| 3 | **Engineer** | Reads both, implements the code, opens a PR | Feature branch + GitHub PR |
| 4 | **Tech Lead** | Reviews the PR diff, posts a review comment | PR comment via GitHub CLI |

Each agent is opinionated about **simplicity** — the PM defines the minimum viable solution, the SA must justify any complexity beyond "use a simple function", the Engineer follows YAGNI, and the Tech Lead's #1 job is rejecting over-engineering.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated (for PR creation and review)
- A git repository for your project

## Installation

Copy the command files to your Claude Code user commands directory:

**macOS / Linux:**
```bash
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/
```

**Windows:**
```powershell
mkdir -Force "$env:USERPROFILE\.claude\commands"
Copy-Item commands\*.md "$env:USERPROFILE\.claude\commands\"
```

That's it. The commands are now available in Claude Code across all your projects.

## Commands

### `/full-pipeline <STORY_ID> <PRD_FILE>`

Runs all 4 agents in sequence. One command, hands-off.

```
/full-pipeline US-14 docs/requirements/US-14-upgrade-value.md
```

### `/product-manager <STORY_ID> <PRD_FILE>`

Runs only the PM agent. Reads your PRD and creates a user story.

```
/product-manager US-14 docs/requirements/US-14-upgrade-value.md
```

### `/solutions-architect <STORY_ID>`

Runs only the SA agent. Reads the user story and creates a technical plan.

```
/solutions-architect US-14
```

Requires: user story must already exist.

### `/engineer <STORY_ID>`

Reads the story and tech plan, creates a feature branch, implements, and opens a PR.

```
/engineer US-14
```

Requires: user story AND tech plan must already exist.

### `/tech-lead <STORY_ID>`

Finds the open PR, reviews the diff, and posts a review comment.

```
/tech-lead US-14
```

Requires: user story, tech plan, and an open PR must already exist.

### `/agent-help`

Displays a reference guide for all commands.

```
/agent-help
```

## Branch Behavior

The pipeline works relative to whatever branch you're on:

- **Creates** `feature/<STORY_ID>` off your **current branch**
- **PR targets** your current branch

So if you're on `dev` and run `/full-pipeline US-14 ...`, it creates `feature/US-14` off `dev` and the PR targets `dev`.

## Project Setup

For best results, set up this structure in your project:

```
your-project/
├── docs/
│   ├── requirements/              # Put your PRD files here
│   │   └── US-14-feature.md
│   ├── stories/                   # Agents write output here (auto-created)
│   └── technical-specification.md # Optional — helps agents understand your product
```

The `docs/stories/` directory will be created automatically if it doesn't exist.

### Technical Specification (Optional)

If your project has a `docs/technical-specification.md`, the agents will use it to understand your architecture, tech stack, conventions, and user personas. This significantly improves output quality.

## Workflows

### Full automation (most common)
```
git checkout dev
/full-pipeline US-14 docs/requirements/US-14-upgrade-value.md
```

### Step-by-step (review between steps)
```
/product-manager US-14 docs/requirements/US-14-upgrade-value.md
# Review the user story, edit if needed
/solutions-architect US-14
# Review the tech plan, edit if needed
/engineer US-14
# Check the PR
/tech-lead US-14
```

### Skip the PM (you wrote the story yourself)
```
# Manually create docs/stories/US-14-user-story.md
/solutions-architect US-14
/engineer US-14
/tech-lead US-14
```

### Just need a code review
```
/tech-lead US-14
```

## Tips

- **Check out the right branch first** — the pipeline branches off and PRs back to whatever branch you're on
- **PRD quality matters** — the better your PRD, the better the output from all agents
- **Story ID format is flexible** — use whatever your team uses (`US-14`, `FEAT-123`, `JIRA-456`, etc.)
- **You can edit between steps** — run agents individually and tweak outputs before continuing
- **Tech spec is optional but valuable** — agents produce much better output when they understand your project

## Design Principles

These prompts are opinionated about how software should be built:

- **Simplicity first** — every agent emphasizes YAGNI and rejects over-engineering
- **PM focuses on WHAT/WHY, never HOW** — no technical details in user stories
- **SA must justify complexity** — the default is always "use a simple function"
- **Engineer follows TDD** — tests alongside implementation, not after
- **Tech Lead blocks on complexity** — unnecessary abstractions are a blocking issue
- **Project-agnostic** — works with any tech stack, any project structure

## License

MIT
