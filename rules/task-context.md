## Bekk task context

Before implementing, drafting a PR or repairing a finding, read the task
and every ancestor, from the goal down. Check the brief, constraints,
decisions, notes and prior attempts. Parentage supplies context, not
permission. Use only the rationale the PR's readers may see.

Give each new top-level task, including a campaign or sidequest, a home
in the project's existing label tree. Check the board's labels by parent
ID and reuse the most specific project label, not both it and its ancestors.
If the project is unclear, ask rather than inventing a category.

Use task parentage for campaigns, features and subtasks, not labels like
`campaign` or a label per story. The Map nests children automatically.
Add another label only when the work really belongs in another project:
each extra placement repeats the whole subtree. Check the result before
dispatch; labels never grant permission.

Keep each story small enough for one focused, reviewable pull request, since
oversized stories stall automated review and accumulate base-branch conflicts.
Before implementing or queueing a task that spans multiple subsystems,
independent changes, or several design decisions, suggest splitting it into
subtasks or a `/campaign` rather than pushing ahead with one large PR.

Record decisions and their reasons on the task as they happen; format
multi-part notes as readable Markdown with paragraph breaks or lists
rather than one dense paragraph. Attach verified planning or handoff
conversations with `session task ID PROVIDER KEY [HOST]` (and worker or
repair runs with `session attempt`), rather than pasting session IDs into
note text. At handoff, leave the outcome, validation, open questions and
PR link so a fresh session can continue without the planning host.

Workers use the supplied context and return results to the publisher, who
records them. Never give workers board credentials. When a worker's `DONE`
reply publishes a PR, format the text after `DONE: ` as the PR description
using the standing Pull Request Descriptions sections (`## tl;dr`,
`## Open Questions` if any, `## Diagram` if any, `## Details`, and
`## Testing`). For UI stories whose approved brief lists `Screenshots`
captions, capture each view, inspect every PNG, and save them as
`$HOME/screenshots/1.png`, `2.png`, and so on in caption order; omit
`## Screenshots`, image tags, and attachment links from the `DONE` reply
because Bekk's publisher uploads those files and inserts `## Screenshots`
automatically. For campaign PRs, Bekk's publisher also inserts
`## Campaign` (goal and story dependency DAG) automatically, so omit it
from the `DONE` reply too. Reviewers and fixers use the shareable PR
rationale, not private tasks or transcripts. If essential context is
missing, report the gap instead of guessing.
