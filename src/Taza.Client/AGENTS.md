# AGENTS.md — Taza.Client

The root `AGENTS.md` also applies to this project. This file adds the Client focus.

## Role of this project

- This is the executable. It owns the window, the views, and user input.
- It calls `Taza.Core` for mail work. It does not speak SMTP or IMAP itself.
- It holds no mail logic beyond what a view needs to show data.

## Skills for this project

- `goo-fsharp` — how to build Goo apps from F# with FunGoo: Cells, views, stores, composition root.
- `goo-widgets-fsharp` — how to drive Goo.Widgets controls from F# (lists, inputs, dialogs).
- `metro-design-system` — Metro principles: type first, content over chrome, no decoration without a job.
- `fsharp-env-capabilities` — pass dependencies as one env value with small capability interfaces. Use it for settings, services, and UI-thread posting.
- `fsharp-native-aot` — apply this skill when a build uses `PublishAot` or `PublishTrimmed`.

## Rules for this project

- Views are plain functions. Shared state goes in a store, not in a view.
- Keep controls controlled: the view shows state, callbacks report change. See `goo-widgets-fsharp`.
- A list that can grow without a bound must virtualize. See `goo-widgets-fsharp`.
