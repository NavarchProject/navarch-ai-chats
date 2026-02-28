# Code quality audit skill

- **Date**: 2026-01-30 06:22 UTC
- **Mode**: agent
- **Model**: claude-4.5-opus-high-thinking
- **Composer ID**: `87b14316-b001-47d3-9832-ecb232596e31`
- **Changes**: 1 files, +1/-0 lines

---

## User

update this to also flag excessive or boilerplate comments, unnecessary abstractions, and other code quality issues

---

## Assistant

Updated the skill with a new "LLM-generated code patterns" section that flags common signs of AI-generated slop:

- Excessive comments that restate what code already shows
- Unnecessary blank lines
- Verbose phrasing ("This function...", "Here we...", etc.)
- Redundant documentation that repeats the function signature
- Over-explained obvious code
- Placeholder TODOs without actionable context
- Defensive over-logging
- Unnecessary helper variables

Also updated the description and marked egregious LLM slop as blocking in the output summary.

---

## User

make the skills not commit to git

---

## Assistant

Added `.cursor/` to `.gitignore`. Since it was already showing as untracked in git status, it won't be committed.

---
