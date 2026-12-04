# AGENTS.md — Taza.Core

The root `AGENTS.md` also applies to this project. This file adds the Core focus.

## Role of this project

- This is the library. It owns accounts, OAuth tokens, SMTP send, IMAP read, and local storage.
- It has no GUI code and no reference to Goo or FunGoo.
- Storage is SQLite. Migrations run in-process with `Migrondi.Core`. JSON uses `JDeck`.

## Skills for this project

- `migrondi-library` — embed `Migrondi.Core` and run migrations from code, not from the CLI.
- `parse-dont-validate` — parse raw mail and server data into domain types at the boundary. Do not pass raw strings deep into the logic.
- `fsharp-performance-types` — choose collections and types for speed and low allocation. Measure before you claim a gain.
- `fsharp-async-composition` — SMTP and IMAP are network work. Compose asynchronous code with correct cancellation and error flow.
- `fsharp-failure-paths` — make network and parse failures explicit in types. No hidden crashes, no silent default values.

## Rules for this project

- Authentication is OAuth only. No password auth.
- Write cancellable work with the `cancellableTask` computation expression from IcedTasks by default. Use `async` where the surrounding API is Async-based. Do not thread a `CancellationToken` parameter through our own functions: cancellation flows implicitly in both forms.
- Some library APIs do not take part in implicit cancellation and need an explicit token. In that case, get the token inside the computation with `let! ct = CancellableTask.getCancellationToken()` and pass `ct` at that call site only.
- Network and parse failures are explicit in the return type, not only as exceptions.
- Do the file operation and handle the failure. Do not guard a read, write, or delete with `File.Exists` first: the check races and the operation repeats the answer. A check that only picks between alternatives is allowed.
- Do not log tokens, passwords, or mail bodies. Log ids and counts only.
