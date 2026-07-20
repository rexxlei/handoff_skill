---
name: flexiv-project-handoff
description: Use when working in the Flexiv VR teleoperation repository and the user says "生成交接文档" or "读取交接文档", asks to end or pause a session with a handoff, or asks a fresh conversation to resume the project.
---

# Flexiv Project Handoff

## Scope

Resolve the Git repository root and require the project marker
`docs/superpowers/specs/2026-07-20-flexiv-project-handoff-design.md`. Stop if the
marker is absent. Treat `PROJECT_HANDOFF.md` at that root as the single handoff
entry. Do not create timestamped archives.

This Skill cannot observe a chat window closing. Generate a handoff only after
the user explicitly asks for one.

## Select The Mode

- On `生成交接文档` or an equivalent close/pause-and-handoff request, run
  Generate Mode.
- On `读取交接文档`, run Resume Mode.
- If the intent is ambiguous, ask one short question before writing.

## Generate Mode

1. Resolve the repository root with `git rev-parse --show-toplevel`. Stop and
   explain if the project marker from Scope is absent.
2. Read `AGENTS.md` completely. Read existing `PROJECT_HANDOFF.md` if present,
   especially `绝对不要再踩的坑`.
3. Derive the task, goal, scope, stage, blockers, and next step from the current
   conversation. Do not infer missing completion claims.
4. Collect only relevant read-only evidence. At minimum run `pwd -P`,
   `git branch --show-current`, `git rev-parse HEAD`, and `git status --short`.
5. Classify each material statement as verified now with evidence, inherited
   and not reverified, inference, or unknown.
6. Treat containers, processes, ROS topics, controllers, network links, and
   hardware connections as dynamic. Never call them current without a fresh
   check.
7. Read `assets/PROJECT_HANDOFF.template.md` and fill every field. Rebuild
   current-state sections. Merge and deduplicate valid pitfalls; delete one only
   when evidence proves it obsolete.
8. Use `apply_patch` to create or replace `<repo-root>/PROJECT_HANDOFF.md`.
   Preserve unrelated files and do not stage or commit.
9. Validate all ten headings, no placeholders, ordered next steps with pass
   conditions, no secrets, and honest ownership labels for dirty files.
10. Report the absolute path and say the next conversation can use only
    `读取交接文档`. Do not start the next planned operation.

## Resume Mode

1. Resolve the repository root and require `<repo-root>/PROJECT_HANDOFF.md`.
   If missing, report it and ask the old session to run `生成交接文档`; do not
   reconstruct state from guesses.
2. Read the whole file and confirm its project path matches the repository.
3. Summarize the task, phase, primary blocker, and first next step briefly.
4. Accept historical code/config evidence as context. Reverify dynamic runtime
   state before relying on it.
5. Continue from `下一步计划` within the documented scope and safety boundary.
   Ask only when the next step requires new authority or a material choice.

## Safety

- Never expose credentials or copy secret values into the handoff.
- Never attribute pre-existing changes to the current session without evidence.
- Never stop containers, nodes, controllers, or hardware merely to hand off.
- Preserve the project's emergency-stop, obstacle-clearance, and coordinate-
  calibration boundaries for real hardware.
