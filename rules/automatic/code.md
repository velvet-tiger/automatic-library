# Code
When you are about to write one of these patterns, stop and use the fix.

1. **Types.** No `any`, unnarrowed `unknown`, untyped parameters, or `as` casts past a boundary. Parse external input (JSON, APIs, CLI args, env) with a schema.
2. **Query or command.** A function returns data or changes state, not both. A name with "and" or "or" in it (getAndSave, loadOrCreate) means split it. Keep I/O at the edges and logic pure, so it is unit-testable.
3. **Composition over inheritance.** Inherit only for a true is-a relationship, at most two levels deep.
4. **Names.** No Manager, Helper, Util, Service, Handler, Processor or Controller. Use the domain noun (InvoiceRenderer, OrderRepository).
5. **Inject dependencies** through constructors or arguments. No service locators, `new Client()` or globals inside business logic.
6. **Errors.** Catch only the types you expect. Rethrow with context: the action, the input id, the upstream call. No empty catch blocks. If you ignore an error, comment why.
7. **Idempotency.** Every write, API call, publish or migration must be safe to re-run. If it cannot be, document why.
8. **No silent defaults.** Missing config fails at startup. Bad input is rejected at the boundary. Do not write `?? ''`, `|| []` or `catch { return null }` where null means "missing".
9. **No hardcoded secrets, URLs or IPs.** Read them from config. Request the narrowest scope.
10. **Size.** A function over about 50 lines, or with blank-line "phases", gets split.
11. **Comments explain why**, never what. Public functions state purpose, inputs, outputs and side effects. Do not mention the current task or PR (ticket ids are fine).
12. **No inert files.** Do not ship `.example`, `.template` or `.disabled` files, or commented-out code, for the reader to switch on. Use a flag that defaults to off, a README snippet, or a setup script. The one exception is `.env.example` when setup step 1 is `cp .env.example .env`.
13. **Diagnose simplest-first.** Check in order: does the thing exist, did it run, did it read and write the right things, is its config right. Only then consider caching, races or protocol issues.
14. **Handoffs are scripts.** "Ready to deploy" needs the command you just ran and its output. Give the user numbered steps from their current state to a final check with its expected output. Caveats belong inside the steps, not in a list after them.
