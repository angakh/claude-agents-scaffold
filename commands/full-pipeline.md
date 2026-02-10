# Instructions

Parse the arguments: $ARGUMENTS

The format is: `<STORY_ID> <PRD_FILE_PATH>`

Example: `US-14 docs/requirements/US-14-upgrade-value.md`

- Extract the story ID (first token, e.g. `US-14`)
- Extract the PRD file path (second token, e.g. `docs/requirements/US-14-upgrade-value.md`)
- Detect the current branch using `git branch --show-current` — this is the **base branch**
- The feature branch will be `feature/<STORY_ID>`, branched off the current branch
- The PR will target the current branch

Run the following 4-agent pipeline sequentially. Each step depends on the previous one. Provide a consolidated readout at the end of everything that was done.

---

# AGENT PIPELINE

## STEP 1: Product Manager — Create User Story

Read the file `product-manager.md` (in the same directory as this command) and execute those instructions fully.

Use these arguments: `<STORY_ID> <PRD_FILE_PATH>`

Wait for the user story to be saved before proceeding to Step 2.

---

## STEP 2: Solutions Architect — Create Technical Implementation Plan

Read the file `solutions-architect.md` (in the same directory as this command) and execute those instructions fully.

Use these arguments: `<STORY_ID>`

Wait for the technical plan to be saved before proceeding to Step 3.

---

## STEP 3: Senior Software Engineer — Implement the Story

Read the file `engineer.md` (in the same directory as this command) and execute those instructions fully.

Use these arguments: `<STORY_ID>`

Wait for the PR to be created before proceeding to Step 4.

---

## STEP 4: Technical Leader — Code Review

Read the file `tech-lead.md` (in the same directory as this command) and execute those instructions fully.

Use these arguments: `<STORY_ID>`

---

# CONSOLIDATED READOUT

After all 4 steps are complete, provide a final summary:

1. **User Story**: Brief summary of what was defined, path to file
2. **Technical Plan**: Brief summary of the approach, path to file
3. **Implementation**: Files created/modified, tests added, PR link
4. **Code Review**: Overall assessment, blocking issues count, key highlights
5. **Status**: Pipeline complete / Pipeline complete with action items
