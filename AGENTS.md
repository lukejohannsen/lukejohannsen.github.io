# AGENTS.md

For every contributor, human or AI. `CLAUDE.md` imports this file.

This repository is the personal site served from GitHub Pages: static HTML and assets, no
build step. There is no gate; how a change is checked is the **This repository** checklist
in `.github/PULL_REQUEST_TEMPLATE.md`.

## Reviewing a change

Two reviewers read a change knowing only what it was for, never how its author reasoned
about it. Both follow the same instructions, `.claude/agents/reviewer.md`, which is kept
identical across these repos; what is particular to this repo is the **This
repository** checklist in `.github/PULL_REQUEST_TEMPLATE.md`.

1. **Before opening a PR**, the coding agent runs the `reviewer` subagent with the ask
   **quoted in the words it was made in**, and the base ref. Never its own
   summary, plan or reasoning: a reviewer handed the author's account tends to confirm
   it. The same ask goes under **Task** in the PR description, with **Acceptance
   criteria** beside it. Skip the review only for a trivial change (a typo, a comment),
   and say so in the PR.
2. **On every PR**, `.github/workflows/claude-review.yml` runs the same reviewer on the
   description and the diff alone and posts its findings as comments. It needs the
   `CLAUDE_CODE_OAUTH_TOKEN` secret and skips with a notice without it; a PR from a fork
   gets no secrets and is not reviewed.

Findings from either are claims, not orders: check each against the code, fix it or say
in the PR why it was rejected. At most two fix-and-review rounds; after that, stop and
show the person the disagreement. Neither reviewer approves or merges.
