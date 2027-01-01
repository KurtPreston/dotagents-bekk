---
name: campaign
description: Plan a graph of stories through one human checkpoint, approve the exact scope once and let Bekk run it. Use for /campaign, including status and revocation.
---

# A native campaign through one checkpoint

Run `bekk native status`. Stop if the native daemon is unavailable. Use
the configured board and its private operator socket, not another queue.
For existing work, read the scope, task state, notes and attempts first.
Do not create replacements or take over a live or uncertain delivery.

## Prepare without dispatch

1. Agree on the goal, exclusions, one trusted repository (`OWNER/REPO` on
   GitHub or `HOST/OWNER/REPO` on Gitea) and target base, and what the user
   will verify at the next checkpoint. Inspect the repo's instructions,
   open PRs and overlapping files. Show the dependency graph and get
   agreement before creating stories. This does not approve writes.
2. Choose the existing project label from the board. Create the goal with
   `bekk native task add human TITLE '{"Labels":[42]}'` (replace `42` with
   the project label ID), verify it with `bekk native task show ROOT`, then
   run `bekk native task start ROOT`. Nest stories and checkpoints under
   the goal, not under a new campaign label. Keep the goal title, goal
   description and story titles shareable for PR readers with no image or
   attachment references (Bekk publishes them in the PR's `## Campaign`
   section; put private rationale in task notes).
   For every story through the stop, use the brief format in
   [sidequest](../sidequest/SKILL.md) but **never queue individually**.
   Create each with `bekk native task add general TITLE ROOT PROFILE_JSON`.
   Set `MergeBase` and an `Execution` object with `Repository`, `Branch`
   and complete `Instructions`. For UI stories, also include `Screenshots`
   captions inside `Execution` (before and after for visual fixes) so
   workers save inspected PNGs to `$HOME/screenshots/1.png`, `2.png`, etc.
   for the publisher to upload. Give each a fresh, unique flat branch under
   the configured prefix, reviewable scope, validation and an explicit
   local-commit-only mandate. Workers return `DONE summary` or `BLOCKED reason`.
   All PRs target the configured base; don't stack dependent changes.
3. Create a human child with `{"Type":"Checkpoint","Description":"..."}`.
   Include a concrete test sheet and acceptance criteria. Use
   `bekk native task needs LATER EARLIER` for each real dependency and
   connect the checkpoint to every terminal story. Parentage doesn't
   constrain dispatch. Leave work after the checkpoint outside the scope.

## One approval, then disconnect

Run `bekk native preview ROOT STOP`, which proposes contextual repair by
default using the repository's configured escalation owner. Pass
`--repair-owner OWNER` when no unambiguous default owner is configured, or
`--no-repair` when the user opts out or the repository lacks
`autoreview.yml` (or cannot support contextual repair). When repair is
included, confirm the escalation login and get explicit approval for up to
two rounds per PR, including pushes, replies, review coordination, stalled
conflict recovery and escalation by label, draft and owner mention. Never
infer those rights from a label.

Show the returned goal, every brief,
edge, branch, test sheet, destination, profile, publisher, public
`Campaign` fields (when `PublishCampaign` is `true`), actions and
digest. Ask for explicit approval of that exact exclusive scope, including
publishing, review automation and squash merges. Never infer it from a
planning decision. A refusal means no approval command.

After approval run `bekk native approve DIGEST` with the returned digest,
then `bekk native status`. Verify the matching entry in `Scopes` has `Mode`
`authorized` and `Scope.Digest`, root and stop match. If the response is
lost, inspect status instead of retrying. If scope changed, start with a new
preview. Record the owner and receipt with `bekk native task note ROOT TEXT`.
Link the graph and stop on the configured board, then leave the daemon in
charge. No polling chat, additional fixer, manual closeout or competing merge
owner.

On resume, inspect `bekk native status`, `bekk native task show ID` and
`bekk native explain ID`.
Report exact blockers, PR links and the verified integrated revisions.
At `checkpoint`, present the test sheet; never accept it. With explicit
operator direction use `bekk native revoke STOP` (or `bekk native revoke --all`),
then reconcile outstanding attempts before any takeover. Revocation cannot
recall in-flight writes.
