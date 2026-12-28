---
name: automatic-subagent-workflow
description: "Use this whenever you are asked to work on a large or complex task, or a task that is likely to require a code or security review. Not required for diffs that only have docs, comments or formatting."
authors:
  - Automatic
---

# Subagent workflow

If you can spawn subagents, follow this workflow. If you cannot, do the work
yourself, run the same reviews afterwards, and state in your final report that
the reviews were self-reviews.

When working, follow the "Agent Problem-Solving Process", if available.

## Token rules

These apply to every step.

- Pass references, not content. Give agents the ticket ID or path, the base
  ref, the commit SHA, and file paths. Do not paste diffs, logs, or findings
  into a prompt. Agents read them from git or from disk.
- Write check output and findings to
  `$(git rev-parse --git-common-dir)/review/<sha>/`. Every worktree can read
  that directory and it is never committed.
- Write files there with a shell redirect, in a command that does nothing else.
  Some harnesses refuse file-editing tools and chained commands outside an
  isolated agent's own worktree. If the redirect is refused too, the agent
  returns the content and you save the file.
- If the ticket is not a file the reviewers can read, save its text and
  acceptance criteria as `ticket.md` in the review directory and pass that path.
  The reviewer agents have no access to issue trackers.
- Subagent return messages follow the return contract for their step, with
  no summary of work done.

## Scope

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

## Reviewer layout

Decide the layout once, after the scope decision. Do not re-decide it after a
fix round.

| Reviews required | Condition                                          | Layout                    |
|------------------|----------------------------------------------------|---------------------------|
| QA only          | Any                                                | One QA reviewer           |
| QA and security  | Under 150 changed lines and no high-risk file      | One combined reviewer     |
| QA and security  | 150 changed lines or more, or any high-risk file   | Two reviewers in parallel |

Changed lines: lines added plus lines deleted, from
`git diff --numstat <base>...<sha>`, not counting lockfiles and generated files.

High-risk file: any file that handles authentication, authorisation,
cryptography, or secrets. If unsure, treat the file as high-risk.

## Steps

1. Spawn a development agent with the task and acceptance criteria. It
   implements, runs tests and static analysis, and commits to a working branch.
   Use the sub-agent-selection skill, if available. It writes each check's full
   output to the review directory, along with checks.txt, which has one line per
   check: the commit SHA, the command, the exit code and the summary line.
   Return contract: branch, commit SHA, and any blocker.
2. Read checks.txt. Confirm that every line names the commit under review, and
   that every required check is present. The required checks are the project's
   tests and static analysis, plus the dependency audit if the diff touches a
   dependency manifest or lockfile. Read a log only if its check failed, and only
   the failing section. Run a check yourself only if it is missing, ran on a
   different commit, or its log contradicts checks.txt. Write that output to the
   review directory in the same way.
3. If a check fails, send the failing check names and log paths to the
   development agent, then repeat step 2. This is not a fix round. If checks
   still fail after one return, stop and report to the user.
4. Spawn the reviewers the layout table calls for, each in its own worktree at
   that commit. Give each one the ticket reference, the base ref, the commit
   SHA, and the review directory path. Do not give them the development agent's
   summary.
    - QA reviewer: the `qa-reviewer` agent, which follows the
      automatic-qa-review skill.
    - Security reviewer: the `security-reviewer` agent, which follows the
      automatic-security-review skill. Also give it the list of files that
      matched the security surface, as a starting point, not a limit.
    - Combined reviewer: the `security-reviewer` agent, asked for a combined
      review, with the same list of security-surface files. It completes the
      security pass and writes `findings-security.md` before it starts the QA
      pass.

   If a named agent is not installed, use a general-purpose agent with the same
   skill or skills, on your largest model at high effort.

   If the layout is two reviewers and worktrees are unavailable, run the
   security review first, then QA.

   Reviewer rules:
    - Get the diff with `git diff <base>...<sha>`.
    - Do not re-run the full test suite or static analysis. The results are in
      the review directory. Run a targeted test only to confirm a specific
      finding.
    - Start from the diff. Read code outside it only to follow a call path a
      finding depends on.
    - Write findings to `findings-qa.md` or `findings-security.md`, one line
      each: ID, severity, file:line, the problem in one sentence, the required
      change in one sentence.
    - Return contract: finding count by severity and the file path for each
      review performed, or "no findings".
5. Read the findings files and merge duplicates. Critical and High findings are
   blocking. The first fix round fixes every finding the change caused, unless a
   fix needs an owner decision or the user gated it. A second round fixes only
   Critical and High findings the change caused. List the rest in the final
   report. Make a fix of a few lines yourself. Do not send it to an agent.
6. Send the same development agent (continue it, do not spawn a new one) the
   findings file paths and any IDs to skip, including those you fix yourself. It
   fixes the rest and commits. Return contract: commit SHA, and for each ID
   "fixed" or "disputed" with one sentence.
7. Repeat step 2 against the fix commit.
8. Send each reviewer one message (continue it): the fix commit SHA and the
   IDs it raised. It reads `git diff <reviewed sha>..<fix sha>` and returns,
   for each ID, "resolved" or "not resolved" with one sentence. Re-check only.
   If a reviewer cannot be continued, for example because its worktree was
   removed, spawn a new one of the same kind. Give it the findings file path,
   the IDs, both SHAs and the review directory of the fix commit.
9. Two fix rounds is the limit for the whole task, whatever the severity of what
   remains. Splitting the task or using a new agent does not reset the count.
   Then stop, list what is open, and ask the user.

## Final report

- Scope decision and which rows of the table applied.
- Reviewer layout used, with the changed-line count.
- Check results.
- Findings, with status: fixed, disputed, or needs the owner. "Needs the owner"
  is allowed only for the four reasons in the Report step of the process rule: an owner
  decision, an explicit user gate, an unrelated item, or a finding past the fix
  round limit. Each comes with one recommendation, or the ticket for an unrelated
  item.
- Anything verified by inspection only.
