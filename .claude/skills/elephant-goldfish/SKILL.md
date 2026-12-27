---
name: elephant-goldfish
description: Google's Elephant-Goldfish method (EGM). Plan with full context, then have a fresh reviewer with no context attack the plan or the diff. Use only when the user names it, such as "elephant goldfish", "egm" or "goldfish review". It pauses for approvals and starts reviewer subagents.
license: Apache-2.0
---

# Elephant-Goldfish

The method is in `.claude/vendor/egm/` at the repository root, copied from google/elephant-goldfish-model. Every `.claude/vendor/egm/...` path below and in its files starts at that root.

1. Read `.claude/vendor/egm/docs/claude.md`, then `.claude/vendor/egm/skills/egm/SKILL.md`, and follow it to pick the workflow. A fix or an existing diff is `egm-lite`.
2. Read `.claude/vendor/egm/skills/<workflow>/SKILL.md` and follow it.
3. Keep its checklists, briefs and reports out of commits. This repository is a public website.
