# Uncommitted changes code review skill

- **Date**: 2026-01-30 06:01 UTC
- **Mode**: agent
- **Model**: claude-4.5-opus-high-thinking
- **Composer ID**: `31df125c-6dbf-4619-a795-509edef03e33`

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

I'll help you create this code review skill. Let me first clarify one thing about where to store it.

---
