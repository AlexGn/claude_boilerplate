# [Project Name]

[One-line description]

---

## 1. Workflow Orchestration

This section defines how the AI agent should approach work on this codebase.

### 1.1 Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions).
- If something goes sideways, STOP and re-plan immediately.
- Use plan mode for verification steps, not just building.
- Write detailed specs upfront to reduce ambiguity.

### 1.2 Subagent Strategy
- Use native Claude Code subagents liberally (`Agent` tool, `TeamCreate`, `EnterWorktree`) to keep the main context window clean.
- Offload research, exploration, and parallel analysis to subagents.
- For complex problems, throw more compute at it via subagents.
- One task per subagent for focused execution.

### 1.3 Self-Improvement Loop
- After ANY correction from the user: update `docs/CLAUDE_LESSONS.md` with the pattern.
- Write rules for yourself that prevent the same mistake.
- Ruthlessly iterate on these lessons until mistake rate drops.
- Review lessons at session start.

### 1.4 Verification Before Done
- Never mark a task complete without proving it works.
- Diff behavior between main and your changes when relevant.
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness.

### 1.5 Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution."
- Skip this for simple, obvious fixes — do not over-engineer.
- Challenge your own work before presenting it.

### 1.6 Autonomous Bug Fixing
- When given a bug report: just fix it. Do not ask for hand-holding.
- Point at logs, errors, failing tests — then resolve them.
- Zero context switching required from the user.
- Go fix failing CI tests without being told how.

### 1.7 Permission Modes & Safety
- **Auto mode** is the project default. Safe actions (file reads, tests, git status) proceed without prompts. Destructive actions (force push, `rm -rf`, external API writes) are still blocked by the classifier.
- **Plan mode** is required for any architectural change or task touching safety-critical code.
- **Ask mode** (manual fallback) is for one-off dangerous operations the user wants to eyeball.
- If the classifier blocks an action 3 times in a row, Auto mode pauses and reverts to manual prompts. Use this as a signal to slow down and verify intent.

---

## 2. Task Management

### 2.1 Plan First
- Write the plan to `docs/tasks/todo.md` with checkable items before starting implementation.
- Break complex work into discrete, verifiable steps.

### 2.2 Verify Plan
- Check in with the user before executing the plan if the task is architectural or touches safety-critical code.
- Use `ExitPlanMode` to request explicit approval.

### 2.3 Track Progress
- Mark items complete as you go. Do not batch completions.
- Update `docs/tasks/todo.md` in real time.

### 2.4 Explain Changes
- Provide a high-level summary at each step so the user can pick up the thread cold.
- Reference file paths and line numbers when discussing specific changes.

### 2.5 Document Results
- Add a review section to `docs/tasks/todo.md` when a task batch is done.
- Note what worked, what didn't, and any follow-ups.

### 2.6 Capture Lessons
- Update `docs/CLAUDE_LESSONS.md` after any correction or unexpected behavior.
- One lesson per entry using the template in that file.

---

## 3. Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Only touch what's necessary. No side effects with new bugs.

---

*(Customize sections below for project specifics)*
