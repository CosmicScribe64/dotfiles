---
name: adversarial-review
description: "Review a PR, branch or diff for correctness bugs with fresh adversarial reviewers. Use before requesting review, after fixes or pushes (including Copilot feedback), or for an adversarial review."
---

# Adversarial review

Finds bugs in a change: wrong behaviour, lost data, false status, and tests that cannot fail. Style is out of scope except breaches of rules the repo writes down, reported as Nits. The reviewer is always a fresh subagent that did not write or discuss the change, briefed to break it rather than confirm it. Three habits:

- **Trace both ways**: follow changed values forward and promised outcomes backward. A missing consumer can leave no changed line to follow.
- **Sweep**: a fixed checklist of defect classes, and every sibling of each instance found.
- **Loop**: a fresh reviewer on every push, fix commits included, until a pass is clean.

## When to run

- Before asking for human review of a PR, and again on every push, including pushes that only answer review comments.
- Keep independent PR review. Compare findings only after the blind pass. A clean check suite or zero open threads is not a review verdict.

## Process

### 1. Pin the pass

1. Review a pushed or committed SHA, never a working tree that will be rewritten. Record `HEAD` as the pass SHA.
2. Base: the PR's merge-base with its target, or the ref the user gives. Check `git rev-parse` and a non-empty diff before dispatching anything.
3. Group `adversarial-review-<branch>-<sha>*.md` reports in the repo's untracked notes directory (`scratch/` or equivalent; replace branch slashes with `-`). Use the latest ancestor with reports covering **all** assigned areas back to a full pass against this base. A lone area report, incomplete pass or changed merge-base calls for a full pass. Record base, head, range, pass type and areas in the report headers.
4. Pick the range:
   - **Full pass** `<base>...HEAD`: no earlier report, or the last reviewed SHA is no longer an ancestor of `HEAD` after a rebase.
   - **Incremental pass** `<last-reviewed>..HEAD`, plus the whole function or component around every hunk. Fixes break their neighbours: a new tie-break, a sibling field left unreset, a README the fix made stale.

### 2. Split by area

List each changed user or system outcome, including what an existing caller must still see. Assign each outcome to one reviewer end to end. For large changes split independent flows, not the layers of a single flow. Give everyone the full changed-file list. Include the nearest unchanged output for comparison (for example, the same selection drives an inspector and camera choice). On an incremental pass include outcomes affected by the fix even when their final consumer did not change.

### 3. Brief

Fill [reviewer-brief.md](reviewer-brief.md) and paste it with [defect-classes.md](defect-classes.md) in full; the reviewer has no other access to them. The brief carries exactly five inputs:

- the range, SHA, worktree path, area's hunks and assigned outcomes
- for a stacked PR, the paths of saved diffs (`gh pr diff <n> > <work-dir>/pr<n>.diff`) of every PR above and below it, so the reviewer can settle producers and consumers that live there
- the spec or ticket text, as requirements; the reviewer also reads standing requirement and architecture documents in the touched directories
- the PR body, under "Author's claims", as statements to verify
- earlier Confirmed findings and their fix commits, under "Verify fixed" on incremental passes. For the final blind full pass use "none"; reconcile the previous fixes against its report during triage.

Everything else the author believes stays out: summaries of what the PR does, focus lists, "already checked", "known gaps", "accepted", "do not re-report". Such lists steer the reviewer away from the code most likely to hold the next bug.

### 4. Dispatch

- Use a general-purpose agent with a terminal and file access, on the strongest model tier available. A read-only search agent cannot run tests or mutations.
- Start one fresh reviewer per area per pass. Nothing from earlier passes carries over except "Verify fixed".
- Give each reviewer its own worktree at the pass SHA in a fixed slot path (`git worktree add --detach /tmp/ar-slot-<n> <sha>`) and remove it afterwards. Parallel mutations in one tree clobber each other and the author's uncommitted work.
- Keep builds warm across passes. For Bazel, give slot `<n>` the persistent `--output_base=/tmp/ar-slot-<n>-ob` (same slot path, so the cache stays valid) and a shared `--disk_cache=~/.cache/ar-bazel-disk`; never delete them with the worktree.
- Parallel agents can share one terminal and read each other's output. Tell each reviewer to read files with its file-reading tool and to redirect every command's output to its own work directory, then read it from there.
- Set no time, word or finding budget. Allow tests, scripts, real data and a browser for UI. Dispatch all areas together in the foreground and wait for every report.

### 5. Triage

1. Match the reports to the pinned range and assigned outcomes. Require a Traced line per changed value, a verdict per class and an Outcomes row per assigned flow. Challenge a "sound" row that stops at an intermediate value, tests only after settling, or never reaches its claimed branch. Request the missing probe. Mark blocked probes **unverified**, not clean and not product bugs. Replace any reviewer who authored the change.
2. **Suspected** items: reproduce each one (failing test, script, data query) or trace its trigger input to the code that produces it, then mark it Confirmed or dropped with that evidence. A dismissal as "misconfiguration", "user error" or "unlikely" cites the producer file:line showing the input cannot arise; when the change's own code writes that input, the item is Confirmed.
3. If independent feedback exists, read both review summaries and inline threads, including resolved ones. Match by reviewed commit, trigger and consequence, not comment count. Compare against the blind reports before disclosing feedback. For a later head, check the intervening diff and replay on the earlier SHA. Distinguish overlap, verified miss, later regression, unreviewed range and unsupported claim. Record the smallest reproducer for each verified miss. A thread's current line or resolved flag is not evidence of when the bug appeared.
4. Show Confirmed items, unverified outcomes, pass SHA, range and report paths. Keep test gaps distinct from observed wrong behaviour.

### 6. Loop

For review-only requests stop after reporting. When fixes are authorized, pair each with a regression test. Repeat on each new commit with fresh reviewers, including fixes for external feedback. Before another review request check the actual PR head matches the reviewed SHA. Close on a clean full pass at that head with no unresolved suspicions or unverified outcomes. After fixes, run the incremental pass first, then a fresh full pass. For the final pass derive outcomes anew from the public entry points and requirements before consulting earlier fixes.
