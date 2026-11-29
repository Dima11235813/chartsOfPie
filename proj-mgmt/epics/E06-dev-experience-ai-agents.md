---
id: E06
title: Developer experience & AI agents
status: in-progress
phase: continuous
---

# E06 — Developer experience & AI agents

## Outcome

Humans and AI coding agents can work on the codebase quickly and safely: clear conventions,
semantic code navigation, task-specific agents and skills, and fast feedback.

## Features

- [x] [F06.1 — Agent guide, subagents, skills & Serena MCP](../features/F06.1-agents-skills-serena.md)
- [ ] F06.2 — Rebrand & relocate: "Charts of Pie" → "Math Art" (see
      [S06.2.1](../stories/S06.2.1-rebrand-math-art.md))
- [ ] F06.3 — Extract `apps/web/src/core` into `packages/core` (needed by E07 for server-side
      validation of saved configs)
- [ ] F06.4 — PR template, CODEOWNERS, Renovate/Dependabot, preview deployments per PR
- [ ] F06.5 — Storybook (or Ladle) for visualizations and controls
- [ ] F06.6 — Commit the Serena-generated `.serena/project.yml` and project memories after first
      activation on a developer machine
- [x] [F06.7 — Session memory and resume/wrap-up commands](../features/F06.7-session-memory.md)
      (`memory/`, `/resume-work`, `/wrap-up`)
