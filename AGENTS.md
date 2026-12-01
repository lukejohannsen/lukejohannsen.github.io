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

1. **Before opening a PR, a review loop of up to three rounds.** Round 1: run the
   `reviewer` subagent with the ask **quoted in the words it was made in**, and the base
   ref. Never your own summary, plan or reasoning: a reviewer handed the author's account
   tends to confirm it. Check each finding against the code; fix it, or reject it with
   the reason. Rounds 2 and 3: resume the same reviewer with your answer to each finding
   (fixed, or rejected and why), so it checks the fixes and does not re-argue what is
   settled. Stop at APPROVED or after round 3. Skip the loop only for a trivial change (a
   typo, a comment), and say so in the PR.
2. **Then report to the person**: the rounds run, what was fixed, what was rejected and
   why, what is still open, and whether another round would be worth it. If the loop
   ended APPROVED, open the PR with that report; if not, wait for the person to say
   whether to run more rounds or open it as it is. The ask goes under **Task** in the PR
   description, with **Acceptance criteria** beside it, and **Verification** carries the
   line `Pre-PR review: APPROVED after N rounds at <commit>` (or the verdict it ended on).
3. **On every PR**, `.github/workflows/claude-review.yml` runs the same reviewer once more,
   cold, on the description and the diff, and posts its findings as comments. After an
   approved pre-PR review it reads only what changed since that commit, plus whether the
   Task and Acceptance criteria are still met; without one, the whole change. It catches
   what was pushed after the loop and what never went through it. It needs the
   `CLAUDE_CODE_OAUTH_TOKEN` secret and skips with a notice without it; a PR from a fork
   gets no secrets and is not reviewed.

Findings from either are claims, not orders: check each against the code, fix it or say
in the PR why it was rejected. Neither reviewer approves or merges.
