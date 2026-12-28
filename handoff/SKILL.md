---
name: handoff
description: Writes a stage handoff to docs/handoff/CURRENT.md so that a fresh agent session can resume the work with the pickup skill. Use only when the user explicitly asks for a handoff at the end of a work stage.
license: MIT
compatibility: Requires a git repository.
---

# Write a stage handoff

The user invokes this at the end of a work stage. Write a handoff that lets a brand-new session continue the work by reading this one file. That session cannot see this conversation, only the repository, so the handoff is its only source of what happened before. Wrong content does more harm than missing content, because the next session will act on it.

## Next stage

Any instructions the user gave when invoking this skill describe the next stage. If there are none, infer the next stage from the conversation and ask the user to confirm it in section 7 of the handoff.

## File location

`docs/handoff/CURRENT.md` at the repository root, one per repository. A new handoff overwrites the previous one; earlier versions live in git history (`git log -p docs/handoff/CURRENT.md`).

This skill modifies no other file.

## Steps

1. **Record live facts.** Run these commands. Their output is the source of truth for the branch, commit hashes, uncommitted files, and time. Never write these from memory.
   - `git status --short --branch`: branch and uncommitted changes.
   - `git log --oneline -8`: recent commits; the first line is HEAD.
   - `date +%Y-%m-%dT%H:%M%z`: current time.

2. **Verify state.** Confirm that this stage's results hold right now.
   - Checks run in this session after the last relevant change can be cited directly as [verified].
   - For anything not yet verified, run only fast, local, free checks, such as the relevant unit tests.
   - Do not run commands that cost money, take long, or have external effects, such as paid APIs, deployments, or sending messages; leave those claims [unverified].

3. **Process the previous handoff.** If `docs/handoff/CURRENT.md` exists, read it first, and run `git diff HEAD -- docs/handoff/CURRENT.md` to see its uncommitted changes before you overwrite it. Every constraint, pitfall, open question, and unfinished step in it must go somewhere:
   - Still valid: carry it into the new handoff. Copy constraints and user requirements verbatim.
   - Now long-term knowledge (project conventions, settled design): still carry it forward, and in your report suggest that the user move it into CLAUDE.md, AGENTS.md, or a design document. Do not edit those files yourself.
   - Obsolete or done: drop it, and list it in your report.

   The next session will not read the old handoff. Anything not carried forward no longer exists for it.

4. **Overwrite `CURRENT.md`.** Follow the template and writing rules below.

5. **Self-check.** Confirm that `CURRENT.md` is at most 150 lines (if longer, some content belongs in a design document; keep only the conclusion and a link here), its frontmatter matches step 1, and sections 2 and 6 satisfy every requirement in the template.

6. **Report, then stop.** Tell the user:
   - The path and line count of the new handoff.
   - If the previous `CURRENT.md` was untracked, or had uncommitted changes other than its `picked_up` line (which the pickup skill adds): that text was never committed and has now been overwritten, so it is not in git history.
   - Which items from the previous handoff were dropped.
   - Which items you suggest moving into long-term documentation.
   - The questions in section 7 that await the user's answer.
   - A reminder if there are uncommitted code changes.

   Do not commit. The user reviews and edits the handoff, then decides when to commit it.

   If this stage's conversation included background explanations meant for the user personally, mention at the end of the report that they may want to save them in their own notes. That content is for humans and does not go into the handoff.

## Template

```markdown
---
date: 2026-10-13T17:40+0800
status: stage-complete        # stage-complete | in-progress (interrupted before the stage was done)
branch: feat/tts-prosody-control
base_commit: d6923be          # HEAD when the handoff was written
worktree: clean               # clean | dirty (if dirty, list the uncommitted files in section 2); ignore CURRENT.md itself
---

# Handoff: <this stage in one sentence> → <next stage in one sentence>

## 1. Goal
What the whole task is meant to achieve and what counts as done. 1 to 3 lines. If the goal has not changed, copy it from the previous handoff.

## 2. Current state
What is true right now. Mark each item [verified] (with the command and its result) or [unverified] (with the command that would verify it).
For half-finished work (the focus when status is in-progress), state what was being changed, the file and line where it stopped, what is still missing, and the next action.

## 3. Done this stage
At most 5 items. Each points to a commit hash or file; do not retell the process.

## 4. Decisions and rationale
Only decisions that constrain later work: what was chosen, the rejected alternatives, and why, or the next session will propose a rejected option again.
If a design document covers it, keep a one-line conclusion and a link.

## 5. Pitfalls and constraints
Approaches that were tried and failed, and why they failed. Things that must not be touched.
Quote the user's explicit requirements and constraints verbatim.

## 6. Next stage
Ordered steps. The first step names the file to change, the line to start from, and the command to run, so the next session can start without asking questions.
End with the completion criteria.

## 7. Open questions for the user
Only questions the user must answer. If there are none, write "None".

## 8. Read first
At most 5 files or documents (path:line), plus the commands that confirm the current state.
```

Do not write a `picked_up` field; the pickup skill adds it, and its absence means the handoff is still waiting.

## Writing rules

1. Spell everything out. Without this conversation, the reader cannot resolve shorthand or references like "the approach from earlier".
2. Point, don't copy. Do not paste code, diffs, or long output; use `path:line` and commit hashes.
3. Keep exact things exact: commands, paths, error messages, and numbers.
4. Write only what affects the next stage. No conversation history, no commentary, nothing that can be read directly from the code.
5. Write in the language the user uses in the conversation. Keep the section numbers, because the pickup skill refers to sections by number.
