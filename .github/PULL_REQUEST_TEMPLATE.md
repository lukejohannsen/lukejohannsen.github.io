<!--
The same template is used in every one of lukejohannsen's repositories; only the
"This repository" checklist differs. Keep the headings as they are: the AI reviewers
find the task and the criteria by them. `gh pr create --body` skips this file, so a
body written on the command line copies these headings.
-->

## Task

<!-- The ask in the requester's own words: quote it, or link the issue or thread it came
from. Do not paraphrase it. A reviewer checks the change against this, not against the
author's summary. -->

## Acceptance criteria

<!-- What done means, one checkable line each, taken from the task before the work
started. Tick a line only when Verification shows it holds. -->

- [ ]

## Why

<!-- The problem or need, so a reader understands why this exists without the diff. -->

## What changed

<!-- The change at the level a reviewer needs. Call out anything non-obvious. -->

## Verification

<!-- What you ran and what it showed: the gate's output, tests, screenshots. -->

Pre-PR review: <verdict> after <N> rounds at <commit>

## Not verified

<!-- What you could not run or try, and why. "Nothing" is an answer. -->

## Review focus

<!-- Where a mistake would hurt most. Point the reviewer there. -->

## Checklist

### Every repository

- [ ] The change does what the Task asks and nothing else; no unrequested refactor rides along
- [ ] This repository's gate (below) passes on this tree, run by the author; output is above
- [ ] Tests cover the change, or Verification says why none can
- [ ] Docs describing this behavior are updated here, or nothing they say changed
- [ ] No secrets, credentials or machine-local files in the diff or the commits
- [ ] Commits follow this repository's conventions (`AGENTS.md`, or `README.md` if none)

### This repository

- [ ] There is no gate: Verification says the page was opened locally
      (`python3 -m http.server`) at desktop and phone width, and nothing overflows
- [ ] Every link and asset resolves, and `CNAME` is unchanged unless the domain is the point
- [ ] A new or changed image ships as WebP with a JPEG fallback, and `assets/og.jpg` stays
      1200×630
- [ ] The title, description and Open Graph tags still describe the page
- [ ] No new third-party script, tracker or font host
