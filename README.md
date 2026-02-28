# Navarch Build Log

Every AI chat session used to build [Navarch](https://github.com/nathanlabel1983/navarch), exported as markdown.

Navarch is a GPU cluster orchestrator — it manages provisioning, health monitoring, and autoscaling of GPU nodes across cloud providers. The entire project was built with AI assistance across Cursor and Claude Code from January to February 2026.

## Structure

```
cursor/          18 composer sessions + 1 inline edits file (Cmd+K)
claude/          16 Claude Code sessions
```

## Stats

| | Cursor | Claude Code | Total |
|---|---|---|---|
| Sessions | 19 | 16 | 35 |
| Date range | Jan 18 – Feb 18 | Jan 25 – Feb 13 | Jan 18 – Feb 18 |

## What's in each file

Each markdown file is a single chat session containing:

- **Header** with date, model, branch, and change stats
- **User/Assistant turns** in chronological order
- **Tool use summaries** (file reads, edits, terminal commands)

## File naming

Files are named `YYYY-MM-DD_topic-slug.md` based on when the session started and Cursor/Claude's auto-generated summary.

## Notable sessions

- `cursor/2026-01-18_generated-proto-defs-git-exclusion.md` — First day, setting up proto definitions and project structure (240 messages)
- `cursor/2026-01-25_gpu-stress-test-simulator.md` — Building the GPU stress test simulator
- `cursor/2026-01-28_node-status-distribution-issue.md` — Debugging node status distribution (170 messages)
- `claude/2026-02-08_docker-provider--simulator-ssh-integration.md` — Docker provider and SSH integration (63 messages, largest CC session)
- `claude/2026-02-12_coordinator-refactor-to-notifier-cp-only-ops.md` — Major refactor of the coordinator system (72 messages)
- `claude/2026-02-13_review-and-curate-mvp-documentation-fix-issues.md` — Final MVP documentation pass
