---
name: sidequest
description: Hand a bounded job to the local Bekk runner. Use for /sidequest or to queue one native task, inspect its attempt and return a link without monitoring a chat.
---

# Queue one native job

Run `bekk native status` first. Stop if the daemon is unavailable or if an
active entry in `Scopes` already owns the target task or repository/branch;
unrelated active campaigns or sidequests do not block a new sidequest.
Use the operator's `BEKK_CONFIG` if set. Never switch boards, launch an
agent directly or fall back to another dispatcher.

1. Inspect `bekk native task list` and `bekk native task show ID`. Reuse
   matching work; surface ambiguity, prior attempts or open questions.
   Confirm the repository, fresh flat branch, instructions, limits and
   dependencies. The operator selects the trusted runner profile.
2. For new standalone work, replace `42` with the existing project label
   ID from the board. Use a safely JSON-encoded profile.
   Write the complete brief in `Execution.Instructions` (and `Execution.Screenshots`
   captions for UI changes, so the worker saves inspected PNGs to
   `$HOME/screenshots/1.png`, `2.png`, etc. for the publisher to upload). The worker must
   only commit locally, never publish. Require `DONE summary` or `BLOCKED reason`.

   ```sh
   bekk native task add general 'Check the build' '{"Labels":[42],"Execution":{"Repository":"example/app","Branch":"check-build","Instructions":"Run the build. Return DONE with the result or BLOCKED and the reason. Do not edit or publish."}}'
   ```

   Add only real prerequisites with `bekk native task needs ID PREREQUISITE`.
   For a campaign story, set `MergeBase` and the parent at creation instead
   of repeating the parent's label. **Stop before queueing**: the campaign
   approval owns those jobs.
3. Show the stored task and confirm its placement and brief before running
   `bekk native queue ID`. Read back `bekk native status`. On a lost reply,
   inspect status and the task before doing anything else. No automatic retry.
4. Report the task link on the configured board (`/tasks/ID`), its state
   and blockers. End the handoff. On resume use `bekk native task show ID`;
   a worker result does not certify a merge. Never approve another scope.
