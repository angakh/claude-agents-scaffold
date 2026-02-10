# Instructions

Display the following help information to the user. Do NOT run any pipeline or agent — just print this reference guide.

---

# AI Agent Pipeline — Help

## Overview

You have a 4-agent SDLC pipeline available as slash commands. These agents process a PRD (Product Requirements Document) through the full software development lifecycle: story creation, technical planning, implementation, and code review.

## Prerequisites

Before using these commands, your project should have:
- A **git repository** initialized
- **GitHub CLI** (`gh`) authenticated (for PR creation and review)
- A **PRD file** describing the feature you want to build
- Optionally, a `docs/technical-specification.md` describing your product's architecture (helps agents write better output)

## Commands

### `/full-pipeline <STORY_ID> <PRD_FILE>`
Runs all 4 agents in sequence. One command, hands-off.

```
/full-pipeline US-14 docs/requirements/US-14-upgrade-value.md
```

**What it does:**
1. PM reads your PRD, creates a user story
2. SA reads the story, creates a technical plan
3. Engineer reads both, creates a feature branch, implements, opens a PR
4. Tech Lead reviews the PR, posts a comment

**Branch behavior:** Creates `feature/<STORY_ID>` off your **current branch**. PR targets your current branch.

**Output files:**
- `docs/stories/<STORY_ID>-user-story.md`
- `docs/stories/<STORY_ID>-technical-implementation-plan.md`
- A GitHub PR with implementation
- A code review comment on the PR

---

### `/product-manager <STORY_ID> <PRD_FILE>`
Runs only the Product Manager agent.

```
/product-manager US-14 docs/requirements/US-14-upgrade-value.md
```

Reads your PRD file and creates a user story at `docs/stories/<STORY_ID>-user-story.md`. Focuses on WHAT and WHY, never HOW.

---

### `/solutions-architect <STORY_ID>`
Runs only the Solutions Architect agent.

```
/solutions-architect US-14
```

Reads the user story at `docs/stories/<STORY_ID>-user-story.md` and creates a technical implementation plan at `docs/stories/<STORY_ID>-technical-implementation-plan.md`.

**Requires:** User story must already exist (run `/product-manager` first or write it manually).

---

### `/engineer <STORY_ID>`
Runs only the Engineer agent.

```
/engineer US-14
```

Reads the user story and tech plan, creates `feature/<STORY_ID>` branch off your current branch, implements the code, runs tests, and opens a PR.

**Requires:** User story AND tech plan must already exist.

---

### `/tech-lead <STORY_ID>`
Runs only the Tech Lead agent.

```
/tech-lead US-14
```

Finds the open PR for this story, reads the user story and tech plan, reviews the PR diff, and posts a review comment on the PR.

**Requires:** User story, tech plan, and an open PR must already exist.

---

## Typical Workflows

### Full automation (most common)
```
git checkout dev
/full-pipeline US-14 docs/requirements/US-14-upgrade-value.md
```

### Step-by-step (when you want control between steps)
```
/product-manager US-14 docs/requirements/US-14-upgrade-value.md
# Review the user story, make edits if needed
/solutions-architect US-14
# Review the tech plan, make edits if needed
/engineer US-14
# Check the PR, then get it reviewed
/tech-lead US-14
```

### Skip the PM (you wrote the user story yourself)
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

---

## Project Setup

For best results, create this structure in your project:

```
your-project/
├── docs/
│   ├── requirements/          ← put your PRD files here
│   │   └── US-14-feature.md
│   ├── stories/               ← agents write output here
│   └── technical-specification.md  ← optional, helps agents understand your product
```

The `docs/stories/` directory will be created automatically if it doesn't exist.

---

## Tips

- **Check out the right branch first** — the pipeline branches off and PRs back to whatever branch you're on
- **PRD quality matters** — the better your PRD, the better the output from all agents
- **You can edit between steps** — run `/product-manager` first, review/tweak the user story, then run `/solutions-architect`
- **Tech spec is optional but valuable** — if you have a `docs/technical-specification.md`, the agents will use it to understand your project's architecture, conventions, and tech stack
- **Story ID format is flexible** — use whatever ID format your team uses (US-14, FEAT-123, JIRA-456, etc.)
