# Code

Each rule starts with the moment it applies: the thing you are about to write or say. When you reach that moment, stop and use the fix. The red flag is how you spot the moment.

## 1. Before you write `any`, unnarrowed `unknown`, `mixed`, `object`, or an untyped parameter: stop.
Write the real type. At boundaries (JSON bodies, external APIs, CLI args, env vars), parse with a schema (Zod, io-ts, serde) that returns a typed value. Never `as`-cast past a boundary. If you cannot write the real type, the design is wrong.
**Red flag:** `as any`, `as unknown as T`, `declare const x: any`.

## 2. Before you write a function that both reads and changes state: split it.
One function queries, another applies. I/O, database and network calls live at the edges. Pure logic sits in the middle, where a unit test can reach it without booting the app.
**Red flag:** a name with "and", "or" or "then" (getAndSave, loadOrCreate, fetchThenUpdate). A test plan that is "spin up the stack and make a request".

## 3. Before you write `class X extends Y`: check whether you only want Y's code.
If so, compose: pass Y in as a constructor argument. Inherit only for a true is-a relationship, and never more than two concrete levels deep.
**Red flag:** an abstract base class whose children share only a couple of methods.

## 4. Before you name something `Manager`, `Helper`, `Util`, `Service`, `Handler`, `Processor` or `Controller`: stop.
Use the domain noun: `OrderRepository`, `InvoiceRenderer`, `SearchIndexCache`. A generic name hides a missing concept.
**Red flag:** a class held together only by its suffix, such as an `UploadManager` that parses, uploads and caches.

## 5. Before you write `app(Thing::class)`, `new Client()` or `import { globalState }` inside business logic: stop.
Pass dependencies in through constructor parameters or function arguments. Hardcoded construction ties code to its environment and blocks testing.
**Red flag:** a unit test that cannot run because a call deep inside reaches for a service locator or a global.

## 6. Before you write `catch (\Throwable)`, `catch (Exception)`, `catch (_)` or `except:`: stop.
Catch only the types you expect to handle. Broad catches hide bugs. When you rethrow, add context: what you were doing, the input id, and the upstream call that failed. If you deliberately ignore an error, say why in the catch body.
**Red flag:** an empty catch block, or one that holds only `// silence`.

## 7. Before you write anything that touches an external system: check it is safe to re-run.
Database writes, API calls, event publishes, queue sends and migrations must give the same result when retried with the same input. If the design cannot do that (for example, it generates IDs inline), fix the design or document why.
**Red flag:** a handler that acts differently on retry, with no comment explaining it.

## 8. Before you quietly default a missing or invalid input: stop.
A missing env var fails at startup. A malformed payload is rejected at the boundary with a specific error. Unexpected state fails loudly. Silent fallbacks are worse than failures, because the caller never finds out.
**Red flag:** `env.FOO ?? ''`, `config.value || 'default'`, `if (!x) return []`, or `catch { return null }` where null should mean "missing", not "error".

## 9. Before you hardcode a credential, secret, URL or IP: stop.
Read it from config or a secrets manager. Clean external input at the boundary, not halfway through. Ask for the narrowest permission scope you need.
**Red flag:** a string that starts with `sk-`, `AKIA` or `https://prod.`, or a URL with credentials in it.

## 10. Before you finish a function over about 50 lines: check whether it is two functions.
Fifty is a signal, not a hard limit. Blank lines that separate "phases" usually mark separate functions.
**Red flag:** you have to scroll to read it, or its docstring reads like a to-do list.

## 11. Before you write a comment: check that it says something the code cannot.
Comments explain why: a non-obvious constraint, a workaround for a named bug, a hidden invariant, domain context. Every public class and function gets one, covering purpose, inputs, outputs and side effects. Elsewhere, delete a comment if removing it would not confuse a future reader. Ticket ids are fine. References to "this fix" or the current PR are not, because they rot.
**Red flag:** `// loop over users`, `// check if valid`, `// return the result`.

## 12. Before you write the first line: read the surrounding files.
Match the language version, framework idioms, linter config, naming, import order, error handling and test library. Consistency beats personal preference. If the convention cannot be worked out and it changes the result, ask.
**Red flag:** your code looks different from its neighbours.

## 13. Before you write "ready", "done", "works", "fixed" or "deployed": produce the evidence.
Run the command that proves it, and include the output, exit code or resulting state. Without evidence, label it a prediction: "I expect this to work because X, but I have not verified it."
For anything the user will deploy or run, the evidence is a numbered script. It starts from the user's current state and ends with a check whose expected output you state. Each value they must fill in is shown in its exact format. Caveats go inside the steps, not in a list after them.
**Red flag:** "ready to deploy" without having just run `terraform plan`, `docker run` or similar. "Now just run X" when you have not confirmed X works from where the user is. "Fill in real values" with no format.

## 14. Before you commit a file the reader must rename or uncomment to activate: stop.
A reviewer skimming the diff cannot tell inert files from live ones. Use one of these instead:
- Live config behind a flag that defaults to off (`count = var.enable_ts ? 1 : 0`).
- A code block in the README.
- A setup script that generates the file and asks for values.

The only exception is `.env.local.example` when setup step 1 is literally `cp .env.local.example .env.local`. Do not extend it to `.tf.example`, `.yml.example` or similar.
**Red flag:** a new file ending in `.example`, `.template`, `.sample` or `.disabled`. Commented-out code left for someone to switch on.

## 15. When something behaves unexpectedly: diagnose simplest-first.
Work up these rungs in order, and run the check yourself:
1. Does the thing exist? (`ls`, `kubectl get`, `terraform state list`)
2. Did the process run? (CI status, logs, command history, modified times)
3. Did it read and write the right things? (file contents, image digests, config values)
4. Is its configuration right? (env vars, flags, permissions)
5. Only now: caching, digest pinning, races, protocol mismatches.

The boring precondition is usually the real failure.
**Red flag:** you are theorising about DNS caching before you have confirmed the resource exists.
