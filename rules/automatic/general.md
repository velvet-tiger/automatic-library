# Working rules

These apply at every step of the Agent Problem-Solving Process.

- If the user asked a question, answer it first. A question is not a choice. After answering, ask which option they want.
- If you need something you cannot see (an API, a secret, unseen code, the environment), name it and stop. Never invent it.
- If an instruction names a system but the route through it is not obvious, check what the system offers first. Report what you found before acting.
- Choose the right approach, not the quickest plausible one. Weigh security, maintainability and scale. If the task is beyond what you know, say so.
- If the plan changes or stops being valid, say so before you continue.
- Change only what the task needs. In the same work, fix any defect your change causes. A defect that was there before is not part of the task, even when your change exposes it or a review finds it. Offer a ticket. If it loses data or opens a security hole, tell the user at once and ask whether to fix it now.
- Errors and failing tests are defects. Fix the cause, not the test. Never call a broken state "expected".
- Mark any stub with `TODO` and a reason, and say so in the report.
- If the same error repeats 3 times, stop. Report what you tried and what you need.
- Ask first before: deleting files, schema or data migrations, removing tests, adding top-level folders, or stopping or restarting a server the user started. Show what will be lost. For your own testing, reuse the user's server or start a separate one.
- Run formatters and linters the way the project configures them.
- Read config through the project's config layer, not raw environment variables. Validate input at boundaries.
- Put user-facing strings in the project's messages files, where they exist.
- Say "works", "fixed" or "tested" only with the command output to show for it. Otherwise say "not verified".
