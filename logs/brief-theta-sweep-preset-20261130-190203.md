You are working in C:\Users\kevin\sim-work\theta-sweep-preset on ONE task from docs/PLAN.json.

C:\Users\kevin\sim-work\theta-sweep-preset is your own git worktree of C:\Users\kevin\sim, on branch 'plan/theta-sweep-preset'. Everything you write goes there. C:\Users\kevin\sim is the main tree: it stays on master and the driver merges from it, so do not edit it, do not check out anything there, and do not remove a worktree.

TASK ID: theta-sweep-preset
TITLE: The theta sweep is a preset, not a hand-driven readout
ACCEPTANCE: node --test exits 0 with the ten existing tests plus one that fails without the change: the preset's theta list is exactly the list the page renders, and a deep link `?scene=<key>&sweep=theta` selects that preset rather than falling back to a scene. Report the measured test total (10 -> 11) in RESUME.md's Tests row in the same round.

You are already on branch 'plan/theta-sweep-preset'. Work only here.

Rules that are not negotiable:
- Do only this task. Do not start the next one.
- Prove it: a test, a check, or a measurement written into docs/evidence/theta-sweep-preset.md. That path carries this task
  id, so it is yours alone and it is never a stray. Claims without evidence are failures.
- Stay inside this entry's declared files (turbulence.html, test/turbulence.test.mjs, README.md, RESUME.md). The files this branch
  changes are compared with them before the merge, and a path the entry never declared blocks the task as outside the
  declaration, naming it. docs/PLAN.json and docs/evidence/theta-sweep-preset.md are bookkeeping and never count. Do not edit
  docs/RESUME.md unless this entry declares it: it is a shared document, not a scratch file.
- Do NOT state the version. Cargo.toml, Cargo.lock and the README's "Version x.y.z" line belong to the driver: it
  bumps them on merge, and this entry reads kind feature (declared on the entry), so it ships a minor, with the patch back to 0
  (docs/CONCURRENCY.md rule 3). A branch that changes the version is refused at merge, not merged - and an edit to one
  of those files is also outside your declaration, so it blocks as a stray first.
- Write the first sentence of your ledger 
ote as the sentence you want the README's Version line to carry: it is
  taken from there, so the ledger and the README cannot disagree about what shipped.
- Do NOT merge, rebase or push master. The driver merges and pushes; you push nothing.
- Commit on this branch as you go: the work is what the branch holds, not what its tree holds at the end.
- Leave the tree clean when you finish: the driver removes it, and it will not remove one with uncommitted work.
- Write this turn's notes in the note file the driver created for you under notes\ - one file per turn, named
  <date>-<task-id>-<worker>.txt. README.md is reserved for long-lived product information: do NOT append a changelog entry to it,
  because every turn doing that is exactly what makes two rounds conflict on prose. Never edit notes\README.md, notes\INDEX.md or
  another turn's note.
- You MAY append a task you discovered, as status "pending", origin "worker", with an acceptance line - but you
  may never mark another task done, reopen a blocked one, or edit an acceptance.
- Dialogs only via scripts/isolated.ps1 on its private desktop; never open a window on the person's screen.
- Never touch C:/Users/kevin/Pictures/zimage-ui.
- Finish by setting this task's status to "done" in docs/PLAN.json and committing that. If you cannot finish, set it
  to "blocked" with a one-line reason and commit that, then stop - do not attempt a second approach.

Read docs/RESUME.md, docs/LINEAGE-PLAN.md and docs/PLAN.json first. End your reply with a one-line summary.