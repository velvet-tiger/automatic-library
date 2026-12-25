## Subagent workflow

If you can spawn subagents, follow this workflow. If you cannot, do the work
yourself, run the same reviews afterwards, and state in your final report that
the reviews were self-reviews.

When working, follow the "Agent Problem-Solving Process", if available.

### Scope

Decide scope from the diff's file list after development is done.

| Diff contains                          | QA review | Security review |
|----------------------------------------|-----------|-----------------|
| Only docs, comments, or formatting     | No        | No              |
| Only tests                             | Yes       | No              |
| Production code, no security surface   | Yes       | No              |
| Any security-surface change            | Yes       | Yes             |

Security surface: authentication, authorisation, routes, controllers, middleware,
input parsing or validation, database queries or migrations, file and path
handling, serialisation, cryptography, secrets, environment config, dependency
manifests or lockfiles, CI and infrastructure config. If unsure, treat a change
as security surface.

### Steps

1. Spawn a development agent with the task and acceptance criteria. It
   implements, runs tests and static analysis, and commits to a working branch.
2. Run tests, static analysis, and dependency audit against that commit.
   Record the results.
3. Spawn the reviewers in parallel, each in its own worktree at that commit.
   Give each one the ticket, the diff, and the check results. Do not give them
   the development agent's summary.
    - QA reviewer: QA Reviewer skill.
    - Security reviewer: Security Reviewer skill.
      If worktrees are unavailable, run the security review first, then QA.
4. Merge the findings. Critical and High findings are blocking. The first fix
   round fixes every finding the change caused, unless a fix needs an owner
   decision or the user gated it. A second round fixes only Critical and High
   findings the change caused. List the rest in the final report. Make a fix of
   a few lines yourself. Do not send it to an agent.
5. Send the other findings that are to be fixed to the same development agent
   (continue it, do not spawn a new one). It fixes them and commits.
6. Send each fixed finding to the reviewer that raised it, for re-check only.
7. Two fix rounds is the limit for the whole task, whatever the severity of what
   remains. Splitting the task or using a new agent does not reset the count.
   Then stop, list what is open, and ask the user.

### Final report

- Scope decision and which rows of the table applied.
- Check results.
- Findings, with status: fixed, disputed, or needs the owner. "Needs the owner"
  is allowed only for the four reasons in the Report step of the process rule: an owner
  decision, an explicit user gate, an unrelated item, or a finding past the fix
  round limit. Each comes with one recommendation, or the ticket for an unrelated
  item.
- Anything verified by inspection only.
