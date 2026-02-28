# Uncommitted changes code review skill

- **Date**: 2026-01-30 06:02 UTC
- **Mode**: agent
- **Model**: default
- **Composer ID**: `39cb7808-9595-4f67-a634-41c9ffc16be8`
- **Changes**: 1 files, +63/-0 lines

---

## User

/create-skill  Help me create this skill for Cursor: 

Review all uncommitted changes in this repository. Run `git diff` to see what's staged and unstaged, and `git status` to understand the full picture.

For each changed file, evaluate and provide feedback on:

## Code Quality & Best Practices
- Naming conventions (variables, functions, types) - are they clear and self-documenting?
- Function/method design - single responsibility, appropriate length, clear inputs/outputs
- Error handling - are errors handled gracefully? Are edge cases covered?
- Code duplication - any opportunities to DRY up the code?
- Appropriate abstractions - is the code at the right level of abstraction?
- Language-specific idioms - does it follow conventions for this language?

## Readability & Maintainability
- Could a new team member understand this code without extensive context?
- Are comments used appropriately (explaining *why*, not *what*)?
- Is the control flow easy to follow?
- Are there any "clever" bits that should be simplified?

## Testing & Verification
- Run the existing tests to make sure nothing is broken
- Identify what new tests are needed for the changes
- Call out edge cases that should be tested (empty inputs, boundary conditions, error paths, concurrency issues if relevant)
- If tests are missing, write them

## Potential Bugs & Issues
- Race conditions, null/nil handling, off-by-one errors
- Resource leaks (unclosed connections, file handles, etc.)
- Security concerns (injection, auth issues, sensitive data exposure)

After your review, provide:
1. A summary of the most important issues (blocking vs. nice-to-have)
2. Specific code suggestions with before/after examples
3. Any tests you've written or recommend writing

---

## Assistant

Creating a Cursor skill for reviewing uncommitted changes from your specification. Checking for an existing `.cursor/skills` directory in the project.

---

## Assistant

Creating the skill as a project skill in `.cursor/skills/review-uncommitted-changes/`.

---

## Assistant

Summary of what was added:

**Skill:** `review-uncommitted-changes`  
**Path:** `.cursor/skills/review-uncommitted-changes/SKILL.md` (project skill, versioned with the repo)

**Contents:**
- **Workflow:** Run `git status`, then `git diff` for staged and unstaged changes; evaluate each changed file; run existing tests; then produce the three-part output.
- **Per-file checklists:** Your four areas (code quality & best practices, readability & maintainability, testing & verification, potential bugs & issues) turned into short checklists so the agent can go through them systematically.
- **Output format:**  
  1. **Summary** – blocking vs nice-to-have.  
  2. **Code suggestions** – rationale plus before/after (or file:line + change).  
  3. **Tests** – tests added and tests recommended, with what they should cover.

**When it’s used:** The agent will use this when you ask to review uncommitted changes, review staged/unstaged diffs, or get feedback on local changes before committing.

**Optional next steps:**
- To use it in all your projects, copy the folder to `~/.cursor/skills/review-uncommitted-changes/`.
- To extend the skill, you can add `.cursor/skills/review-uncommitted-changes/examples.md` with sample review outputs or `reference.md` with extra criteria (e.g. language-specific rules).

---
