# Cursor skill creation

- **Date**: 2026-01-30 06:01 UTC
- **Mode**: agent
- **Model**: default
- **Composer ID**: `f3a78695-7110-4556-afb4-f5a8fdd746fb`

---

## User

/create-skill  Help me create this skill for Cursor:

---

## Assistant

To create the skill, I need a bit more detail about what you want it to do.

Please share:

1. **Purpose and scope** – What task or workflow should this skill help with? (e.g. “review PRs with our standards”, “generate commit messages from diffs”, “query our DB schema”, “run the navarch simulator and interpret results”.)

2. **Target location** – Should it be:
   - **Personal** (`~/.cursor/skills/`) – available in all your projects, or  
   - **Project** (`.cursor/skills/` in navarch) – only for this repo?

3. **When it should run** – In what situations should the agent automatically use this skill? (e.g. “when the user says ‘review my PR’ or ‘write a commit message’”.)

4. **Anything special** – Any domain knowledge, formats, or examples the skill must include? (e.g. “must follow AGENTS.md and Google Developer Documentation Style”, “must use our report template”.)

Reply with those four (even briefly), and I’ll draft the skill structure and content for you.

---

## User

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

personal

---

## Assistant

Gathering uncommitted changes and reviewing them against your criteria.

---
