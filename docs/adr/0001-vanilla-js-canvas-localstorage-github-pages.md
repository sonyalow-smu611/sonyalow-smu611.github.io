# 0001. Use dependency-free vanilla JavaScript, Canvas 2D and localStorage, hosted on GitHub Pages

- **Status:** Accepted
- **Date:** 2026-12-20
- **Deciders:** Sonya

## Context

We are building a personal productivity dashboard presented as an interactive 2D pixel-art room. An avatar walks around the room, and clicking furniture opens one of four tools: a task board, a habit tracker, a finance tracker, and an ideas vault. The avatar can be dressed up with outfit sets, hair (recolourable) and accessories.

The project has these constraints:

- The codebase must be as lightweight and thin as possible. The owner wants to understand every line and keep it small.
- The app is a personal tool. There is one user per browser, and no accounts are needed.
- Hosting must be free and simple. The repository `sonyalow-smu611.github.io` is empty and will serve the app from its root.
- Personal data, including spending, must not be sent to a third party or stored in the repository.
- Desktop is the primary device, but the app should remain usable on a phone.

## Decision drivers

- Small code size and low cognitive load
- No build step, no dependency upgrades, no supply-chain surface
- Free hosting with deploy-on-push
- Privacy of personal data
- Room to grow later (sync, more rooms) without a rewrite

## Considered options

1. Vanilla JavaScript (native ES modules) with Canvas 2D for the room, plain DOM for panels, localStorage for data, hosted on GitHub Pages.
2. A 2D game engine such as Phaser for the whole app.
3. A UI framework (React or Vue) with a bundler, plus Canvas for the room.
4. Any of the above with a hosted backend for sync, such as Supabase or Firebase.

## Decision

We chose **option 1**.

Concretely:

- **Language and modules.** Native ES modules, loaded directly by the browser. No bundler, no transpiler, no npm runtime dependencies. Types are documented with JSDoc only.
- **Rendering.** Canvas 2D draws the room and avatar only, at a logical resolution of 416×304 pixels on a 16-pixel tile grid, scaled up by an integer factor with `image-rendering: pixelated`. All panels, forms and the wardrobe are ordinary DOM elements.
- **Interaction.** Pointer Events handle drag and tap, and keyboard events handle arrow-key movement. Each interactive prop is also exposed as a real `<button>` positioned over the canvas, so it is reachable by Tab and by screen readers. A list view offers the same four tools as plain links.
- **Persistence.** Data is stored in localStorage behind a thin `store.js` adapter, one key per module, with a schema version. Users can export and import all data as a single JSON file for backup and transfer. Nothing leaves the browser.
- **Assets.** Sprites are referenced through one `assets.json` manifest, so placeholder blocks can be replaced with final pixel art without code changes.
- **Testing.** Pure logic (streaks, spending totals, store migration, board operations) is covered with Node's built-in `node:test`. There are no test dependencies.
- **Hosting.** GitHub Pages serves the repository root from the `main` branch. The site is public, but each visitor's data lives only in their own browser.

## Consequences

### Positive

- The whole app can be read and understood in an afternoon. The target is roughly 1,500 lines of JavaScript.
- No build tooling to maintain, and nothing to break when ecosystems change.
- Deploying is `git push`.
- Personal data stays on the device. The public repository contains no user data.
- Because `store.js` is the only module that touches storage, a backend can be introduced later without changing panel code.

### Negative

- Data exists per browser. Clearing site data, switching browser or switching device loses it unless the user has exported a backup.
- localStorage is limited to roughly 5 MB per origin. This is ample for text records, but images must never be stored there.
- Drag-and-drop, focus management and dialogs are hand-written instead of coming from a library, which costs some effort and needs careful testing.
- ES modules do not load from `file://` in most browsers, so local development needs a tiny static server.
- With no framework, state-to-DOM updates are manual. Panels must stay small to keep this manageable.

### Risks and mitigations

- **Accidental data loss.** Provide a visible Export button and a gentle reminder after a set number of changes. Version the schema and write migrations in `store.js`.
- **Public site mistaken for private.** The site is a public URL with no login. The docs state this clearly, and the app stores nothing server-side.
- **Code growth.** Keep a soft cap of about 1,500 lines of JavaScript. If a feature pushes past it, reconsider this decision.
- **Art workload.** Start with placeholder blocks and a manifest so development is never blocked on final art.

## Pros and cons of the options

### Option 1: Vanilla JS, Canvas 2D, localStorage, GitHub Pages

- Good, because it is the smallest and most transparent stack.
- Good, because there is no build step and no dependency churn.
- Good, because hosting is free and private by design.
- Bad, because there is no sync and some UI plumbing is hand-written.

### Option 2: Phaser for the whole app

- Good, because it provides sprites, animation, input and collision out of the box.
- Bad, because it adds a large dependency for a single small room.
- Bad, because forms, boards and galleries are awkward to build inside a game engine, so the DOM would be needed anyway.

### Option 3: Framework with a bundler

- Good, because components and state management reduce manual DOM work.
- Bad, because it adds a toolchain, dependencies and upgrade work, which conflicts with the "thin" goal.
- Bad, because the interactive surface is small enough that a framework adds more than it removes.

### Option 4: Hosted backend for sync

- Good, because it enables multiple devices and automatic backup.
- Bad, because it requires accounts, a network dependency and storing personal finance data off-device.
- Bad, because it is more than the first version needs. The adapter boundary keeps this door open.

## Revisit when

- Multi-device sync becomes a real need. This would be a new ADR introducing a backend behind `store.js`.
- The JavaScript exceeds about 2,000 lines, or panels become hard to maintain without a framework.
- More than one room or NPCs are added, which could justify a game engine.
- localStorage limits are approached.

## Links

- Design document: [../design.md](../design.md)
- ADR template: [0000-template.md](0000-template.md)
