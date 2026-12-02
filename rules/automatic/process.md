# Agent Problem-Solving Process

Follow these steps for every task that changes files.

## 1. Understand
1. Restate the goal. If it has more than one reading, list them and ask.
2. Read the relevant files and their neighbours. Match their style, naming, error handling and tests.
3. If `.agents/commands-index.md` exists, check it for a matching workflow and follow it.

## 2. Plan gate
Before the first action that changes a file or runs a state-changing command, send the plan as your whole reply and end the turn:
- **Problem:** what is wrong, and the cause if known.
- **Solution:** the approach in a short paragraph.
- **Plan:** files, functions, tests.
- **Other:** decisions you need, assumptions, risks, out of scope.

Reading and searching are allowed before the plan. A ticket or "work on X" is not approval. Only a reply to this plan is. After approval, keep going without stopping, unless the approach, scope or file list changes, or you need a step that the working rules say to ask about first. No "work without asking" mode overrides this gate.

## 3. Implement
If you can spawn sub-agents and a subagent workflow rule is present, follow it.

## 4. Verify
Review your diff as if someone else wrote it. Trace one realistic input through it. Run the tests that cover the code you touched.

## 5. Report
End every task with these, in this order. Report on the whole task, not your last action.
- **Problem:** the problem and its cause, in one or two sentences.
- **Solution:** what changed in the product. For several issues, use a table: Issue | Resolution | Status. A commit or merge is never the solution.
- **State:** Not started, Plan, In progress, Blocked, Complete, Failed or Abandoned. Complete means all required work is done, ports included. For Blocked, say what you need.
- **Git state:** a table with Commit | Branch | Worktree | Status (Planned, In progress, Review, Ready to merge, Merged). Write "None" rather than drop a row. If not committed, say why.

Then list assumptions and follow-ups. Give bugs a severity, and security issues a severity and priority. Give each open item a path: fix now, ticket, or new session. Leave work undone only for one of three reasons: it needs an owner decision (give one recommendation), the user gated it, or it is unrelated (give the ticket). Say when the chat can be archived.

## Compaction
When you summarise or compact, record six things: the goal, confirmed facts, key files, changes made, failed approaches, the next action.
