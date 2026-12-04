# AGENTS.md — Taza

## What this is

Taza is a desktop email client. It uses Metro design principles.
The GUI framework is Goo, with the FunGoo F# bindings (`FunGoo.Metro`, `FunGoo.Mvu`).

Projects:

- `src/Taza.Core` — library. Mail logic, data, storage. No GUI code.
- `src/Taza.Client` — executable. GUI only. It consumes `Taza.Core`.

## Communication

- Write in ASD-STE100 Simplified Technical English. Short sentences. One idea per sentence.
- No essay-style prose in chat, docs, or comments, unless the user asks for it.
- Use lists for steps and facts.

## Setup

First commands in a fresh checkout, in this order:

1. `dotnet tool restore`
2. `dotnet build`

These two must always work. If one fails, that failure is the first problem to fix.

Also run `dotnet test`. It is worth running, but it is not mandatory: tests may fail, and a test failure alone does not mean the setup is broken.

## General rules

- These files give guidance only. Do not put plans, roadmaps, status, or facts that go stale as the code evolves in an `AGENTS.md` file.
- Package versions live only in `Directory.Packages.props` (Central Package Management). Do not put `Version` on a `PackageReference`.
- Keep library projects free of a `RuntimeIdentifier`.
- Verify with `dotnet build Taza.slnx` before you say work is done. Report the result.
- Testing rules live in `tests/AGENTS.md`. Read it before you write or change a test.
- Do not commit, push, or publish without an explicit instruction. Never force push: if a force push is needed, tell the user to do it.
- Before a commit, run `dotnet fantomas .` and format all F# files.
- Comments go in the signature (`.fsi`) file. Only a comment about an implementation quirk stays in the `.fs` file.
- In a file that has an `.fsi`, do not mark values `private`. Hide a value by leaving it out of the `.fsi`.
- Never put conversation, plans, reasoning, or review notes in code, comments, tests, or docs. A comment states a constraint the code cannot show.

## Skills for all work in this repo

Read and apply these skills for any F# code you write or review here:

- `fsharp-function-parameters` — how to shape function parameters and argument lists.
- `fsharp-module-shape` — the required shape of an F# file and service module.
- `fsharp-idiom-review` — check F# is idiomatic, not C# with F# syntax.
- `fsharp-signature-files` — every library file gets an `.fsi` that shows only the public API.

The `AGENTS.md` file in each project folder adds the skills for that project. Both files apply: this file first, then the project file.
