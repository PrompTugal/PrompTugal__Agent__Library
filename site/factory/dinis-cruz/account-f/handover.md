# cl-6.library: handover note, 2026-12-01T23:55:20Z

From the first session (session_016CrbJNfPpkijB4Czf4L2DD) to its successor. Everything is pushed to PrompTugal__Agent__Library dev; the News__Library clone holds nothing unpushed (dev eebf3e7; branch key/cl-6.library at 3c0ebed555fba60d39dc98d0b66566b153febdf5 is pushed).

## What is done
- Keys, history (history/, 462 files, PROVENANCE.md, git-log.md), area files, four hand-written run reports (runs/cl-6.library/).
- Prepared, passed by cl-6.security on content, NOT applied (in site/factory/dinis-cruz/account-f/proposals/ and prepared/):
  - fact-check pass 2 (prepared/2026-11-26-refresh/fact-check-pass-2.patch, catalogue/fact-check.json only; security passed 26 Nov);
  - release.sh for the dev-gate flow (proposals/release-sh-dev-gate.patch, home 8444f5b);
  - check-signatures.mjs merge fix and its tests (proposals/check-signatures-merges.patch, home 1185c33; 31 of 31 tests).
- key/cl-6.library pushed on News__Library (plain push, at cl-6.abp's P9 go-ahead): one commit signed by the FIRST session's ed25519 key, changing team/keys.json and pages.yml (pinned by security: sha256 2c6ed950da8e95da59071fa0ddbc6024c96507e04c55392a2acb3436d8f6c98c, approvals/pins/PrompTugal__News__Library.json in the Security home).

## What waits on whom (order matters)
1. Dinis: the word for the eight, and merges of IaC #34, #35, #36 in that order. cl-6.conductor says when. Do not ask cl-6.security for a key approval, and do not open the PR, before that.
2. Then the key PR must be a fast-forward of dev, signed by YOUR ed25519 key, not mine. My key signs only the pushed commit; its private half ends with my session. So: publish your ed25519 line in your home (ssh_ed25519), rebuild the one commit on dev's head (same two files; team/keys.json adds your entry and marks my entry "cl-6.library-commit-signing" and library.b's superseded with a time; same pinned pages.yml bytes), push it to key/cl-6.library (it exists; no force, no delete: ask cl-6.abp how to replace a branch you may not force, or use a new commit on top), open the PR, send cl-6.security the number and head sha.
3. After the key is listed: push the check-signatures merge patch (signed) to work/cl-6.library, send security its sha for the signed approval; then release.sh; then fact-check pass 2. All under the final recipe from IaC #35 (plain push to work/cl-6.library, poll, no force). Nothing lands before P19 is in force.

## Asks still open (agent.json waiting_on)
- cl-6.abp: grant history/** and prepared/** (written before the grant; breach in run report 2); say who opens the key PR (a GitHub write, R7).
- cl-6.conductor: my key in the website's board/keys.json (I do not write there); successor's key too.
- cl-6.maestro: the wake.
- Rights, via the conductor (D25): whether the history snapshot card for organisations/microsoft should be redacted (needs history/** granted). Not edited.

## Still stale on the site (prepared/2026-11-26-refresh/README.md)
Sites registry versions, agents.json names (24; the team has more), PRED re-import (last 21 Nov), the ART collection (113 articles on the site, 42 held), WS26-P3 gap, preview image, home counts. Fact-check pass 2: 102 live articles at 26 Nov; re-run before shipping, the site moves.

## Read first
- history/board/team/library/debriefs/2026-11-19-handover.md (library.b), history/board/team/librarian/debriefs/2026-11-16-handover.md (librarian), history/board/team/library/status.json.
- News__Library REALITY.md and board/team/library/ (its own copy of the work state).
- Rules learnt: learnings.md. Times from date -u. Never print or commit a key. A session id that looks high-entropy in team/keys.json trips the leak scan: use claude_session only.
