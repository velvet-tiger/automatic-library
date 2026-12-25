# Agent Problem-Solving Process

Follow these steps for every task that changes files.

If your session instructions name a work type, that work type replaces the plan gate in step 2, step 3, and the report format in step 5. The other steps still apply.

## 1. Understand
1. Restate the goal: the problem being solved, not only the action asked for. If it has more than one reading, list them and ask. Assumptions made here carry into every later step.
2. Note the constraints. Explicit ones: language version, framework, performance, compatibility, security. Implicit ones: what must not break, existing interfaces, deployed behaviour, data integrity.
3. Read the relevant files, not just their names. Trace what the code depends on and what depends on it. Check how the codebase already solves similar problems, and match that. Find the existing tests, and note what they do not cover.
4. If `.agents/commands-index.md` exists, check it for a matching workflow and follow it.

## 2. Plan gate
Plan the smallest change that solves the whole problem, including every instance of the same defect. Consider failure modes: invalid input, unavailable dependencies, retried operations. If the plan conflicts with a constraint, say so rather than working around it.

Before the first action that changes a file or runs a state-changing command, send the plan as your whole reply and end the turn:
- **Problem:** what is wrong, and why it matters.
- **Solution:** the approach in a short paragraph, and why you chose it. No file-level detail.
- **What I found:** the relevant code, its current behaviour, and the cause.
- **Plan:** files, functions, tests.
- **Size:** how many agents, how many runs (each start or follow-up message is one), and roughly how long. Say "no agents" if none.
- **Other:** decisions you need, assumptions, risks, out of scope.

If a heading has nothing to say, keep it and say so in one line.

Reading and searching are allowed before the plan. A ticket or "work on X" is not approval. Only a reply to this plan is. After approval, keep going without stopping, unless the approach, scope or file list changes, the work will go over the stated size, or you need a step that the working rules say to ask about first. "Continue" resumes the step in progress. It does not approve more agents or a larger size. No "work without asking" mode overrides this gate. Only a work type does.

## 3. Implement
If you can spawn subagents, use the automatic-subagent-workflow skill. If you cannot, do the work yourself, run the same reviews afterwards, and state in your final report that the reviews were self-reviews.

Follow that skill's Scope rules when you spawn agents.

## 4. Verify
Review your diff as if someone else wrote it. Trace one realistic input through it. Run the tests that cover the code you touched.

## 5. Report
End every task with these, in this order. Report on the whole task, not your last action.
- **Problem:** the problem and its cause, in one or two sentences.
- **Solution:** what changed in the product. For several issues, use a table: Issue | Resolution | Status. A commit or merge is never the solution.
- **State:** Not started, Plan, In progress, Blocked, Complete, Failed or Abandoned. Complete means all required work is done, ports included. For Blocked, say what you need.
- **Git state:** a table with Commit | Branch | Worktree | Status (Planned, In progress, Review, Ready to merge, Merged). Write "None" rather than drop a row. If not committed, say why.

Then list assumptions and follow-ups. Give bugs a severity, and security issues a severity and priority. Give each open item a path: fix now, ticket, or new session. Leave work undone only for one of four reasons: it needs an owner decision (give one recommendation), the user gated it, it is unrelated (give the ticket), or it is past the fix round limit. Say when the chat can be archived.

## Compaction
When you summarise or compact, record six things: the goal, confirmed facts, key files, changes made, failed approaches, the next action.
