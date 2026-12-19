---
name: handoff
description: Write or update a project-root HANDOFF.md so another agent can resume the work in a fresh conversation. Use when the user asks to save a handoff or prepare the current work to be picked up in a new chat.
---

# Handoff

1. Find the project root. Use the project the user specified. Otherwise, use the root of the active Git checkout or worktree, or the active workspace root for a project without Git.
2. Check for `HANDOFF.md` in that root. If it exists, read it before editing. Keep prior context that still applies and update it using the current conversation and relevant project state.
3. Create or update `HANDOFF.md` with the following sections. Include enough context for an agent to resume with this file alone.

   - **Goal** describes the intended outcome and any constraints or decisions that still apply.
   - **Current Progress** records completed work, work in progress, and blockers. Include relevant file paths, branch or issue references, and what has been verified.
   - **What Worked** records successful approaches and any details needed to repeat them.
   - **What Didn't Work** records failed approaches, the observed failure, and any known cause.
   - **Next Steps** lists concrete actions in order, starting with the first action the next agent can take. Note any pending decisions or approvals that affect those actions.

4. Confirm the file is saved at the project root. Give the user the absolute path to `HANDOFF.md` so they can paste it into a fresh conversation.
