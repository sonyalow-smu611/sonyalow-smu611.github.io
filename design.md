# Pixel Life Room: Design Document

- **Status:** Draft v1, approved for build
- **Date:** 2026-12-20
- **Owner:** Sonya
- **Related:** [ADR 0001](adr/0001-vanilla-js-canvas-localstorage-github-pages.md)

## 1. Overview

Pixel Life Room is a personal productivity dashboard presented as a cozy 2D pixel-art bedroom. A dress-up avatar walks around the room. Clicking a piece of furniture opens a tool:

| Furniture | Tool |
| --- | --- |
| Desk with laptop | Task boards |
| Plant shelf | Habit tracker |
| Piggy bank | Finance tracker |
| Bookshelf | Ideas vault |
| Wardrobe | Avatar dress-up |

One corner of the room is intentionally left empty so new features can be added later.

## 2. Goals and non-goals

### Goals

- A delightful, cohesive pixel-art world that makes daily tracking feel like a game.
- A thin codebase: no build step, no runtime dependencies, roughly 1,500 lines of JavaScript.
- Private by design: all data stays in the browser, with export and import for backup.
- Works well on desktop and is usable on a phone.
- Accessible: every tool is reachable without the mouse, and a plain list view exists.

### Non-goals for v1

- Cloud sync and accounts
- Installable PWA and offline guarantees
- Category budgets and spending alerts
- Sound
- Additional rooms, NPCs and multiplayer

## 3. Visual design

### 3.1 Style

Top-down-leaning hybrid room: a wall band across the top and a floor area below, with furniture drawn front-on. The look is warm and cozy: cream and peach walls, olive green and mustard accents, dusty pink highlights, soft shadows, and small decorative details such as framed pictures, shelf clutter and plants.

The reference images are mood boards only. All art is original: drawn from scratch, or recoloured from a free asset pack whose licence permits it. No tracing or reuse of reference artwork.

### 3.2 Canvas and grid

- Logical resolution: **416 × 304 px**, which is a 26 × 19 grid of 16 px tiles.
- Integer scaling: 3× on desktop, 2× on narrow screens. Never fractional.
- CSS `image-rendering: pixelated` on the canvas. The scale factor and logical size are single constants so they can be changed later.
- Wall: tile rows 0 to 4. Floor: tile rows 5 to 18. Props may overlap both and are drawn in order of their bottom edge.

### 3.3 Room layout

Positions are in tiles as `x, y, width, height`. They are indicative and will be adjusted once final art exists.

| Item | Tiles | Notes |
| --- | --- | --- |
| Bookshelf (ideas) | 1, 1, 5, 5 | Wall furniture, top left |
| Window | 11, 1, 4, 3 | Decorative, shows time of day |
| Wardrobe | 21, 1, 4, 6 | Top right |
| Desk and laptop (tasks) | 1, 7, 6, 5 | Laptop screen shows four mini columns |
| Plant shelf (habits) | 21, 8, 4, 4 | Three pots that grow with streaks |
| Piggy bank and table (finance) | 1, 13, 4, 5 | Bottom left |
| Rug | 9, 12, 7, 4 | Decorative, walkable |
| **Empty corner** | **20, 14, 6, 5** | **Reserved, no collision, left blank** |
| Avatar start | 12, 9 | Centre of the floor |

The empty corner stays visually plain, with a faint rug edge or shadow at most. A `?dev` URL flag draws it as a dashed rectangle.

### 3.4 Avatar

- Frame size: **24 × 40 px**. This is chunky 16-bit scale, and it fits the room proportions better than larger sizes.
- Animations: idle (2 frames) and walk (4 frames) in four directions. Left and right may share frames by mirroring.
- The avatar is a girl with a cute face: large eyes, blush and a small mouth.
- Layers, drawn in this order: body and face, outfit set, hair back, hair front, accessory.
- Outfit sets replace top, bottom and shoes together. Hair has styles and a free colour. There is one accessory slot (ribbon, glasses, cat ears, hat).

### 3.5 Typography and panel style

- Pixel font for headings and labels. A readable system font for form inputs and long text.
- Panels are bordered cards with stepped pixel borders drawn using `box-shadow`, no images.
- Palette is limited to around 16 colours, held as CSS variables so a dark theme can be added later.

### 3.6 Motion

- Panels slide up from the clicked prop with a smooth, non-bouncy spring and can be dismissed by dragging down or pressing Escape.
- Cards lift slightly while dragged and settle with a short ease.
- Animations are interruptible: a new input mid-animation redirects it rather than waiting.
- With `prefers-reduced-motion`, panels cross-fade and avatar easing is removed.

## 4. Interaction design

### 4.1 Movement

- **Arrow keys:** move at a fixed speed in pixels per second. Diagonal speed is normalised.
- **Drag:** pointer down on the avatar and move. The avatar follows the pointer, keeping the grab offset, clamped to the walkable floor.
- **Tap or click floor:** the avatar walks to that point with an ease-out.
- Pointer capture keeps a drag alive when the pointer leaves the canvas.
- The avatar's feet box (about 12 × 6 px) is tested against furniture collision rectangles.

### 4.2 Hotspots

- Each interactive prop has a trigger radius of about 20 px. When the avatar is within it, the prop glows and a small "!" bubble appears.
- Space or Enter opens the nearest hotspot. Clicking or tapping a prop opens it directly.
- Every hotspot is also a real `<button>` overlaid on the canvas with an accessible name, so Tab reaches it.

### 4.3 List view

A toggle switches to a plain list of five links (Tasks, Habits, Finance, Ideas, Wardrobe) that open the same panels. This provides a fallback for screen readers, small screens and anyone who prefers no game.

## 5. Features

### 5.1 Task boards

- A fixed set of four columns on every board: **Not started, In progress, Review, Completed**.
- A **Main** board always exists. It can be renamed but never deleted.
- Users can create **project boards** with a name and colour. A tab strip at the top of the panel switches between boards, and scrolls horizontally when it overflows.
- A card belongs to exactly one board. A "Move to board" action in the card menu transfers it.
- Deleting a project board asks for confirmation and archives its cards, so they can be restored.
- The Main board shows only its own cards.
- Card fields: title (required), due date (optional), notes (optional). Overdue cards show a red mark.
- Drag cards between columns and reorder within a column. On phones, columns scroll horizontally with snap.
- The laptop sprite shows a tiny four-column preview with counts from the active board.

### 5.2 Habit tracker

- The panel opens with overview statistics: best current streak, this week's completion percentage, and total logs.
- Each habit is one vertical card. Three cards fill the row. More habits wrap to the next row.
- Cards show icon, name, current streak, a 7-day dot row and a fill bar.
- Tapping a card opens a pop-up form to log today. Entries can be backfilled for the last 7 days.
- **Creating a habit** requires choosing an input type:
  - **Check:** yes or no.
  - **Number:** typed value with an optional unit and target.
  - **Radio:** pick one from author-defined options.
  - **Dropdown:** pick one from author-defined options.
  - **Text:** open-ended entry.
  - **Hybrid:** pick from the options or type a custom value.
- **Done rule:** each habit has an optional target. With a target, a day counts as done when the logged value meets it. Without a target, any entry counts.
- **Streak rule:** one missed day resets the streak. "Day" means a calendar day in the device's local time, ending at midnight.
- The plant shelf shows three pots whose size reflects the three most active habits' streaks.

### 5.3 Finance tracker

- Monthly view with a month switcher. Months are calendar months.
- Header shows the total spent in the selected month.
- Breakdown by category as horizontal pixel bars, sorted by amount. No chart library.
- A floating "+" opens a pop-up card with **Amount**, **Category** (chip picker) and **Remarks** (optional).
- Past entries can be edited and deleted from a recent entries list.
- Currency defaults to SGD and can be changed in settings. Amounts are stored as integer cents.
- Categories are user-editable: add, rename, reorder and delete. Deleting a category in use reassigns its entries to "Uncategorised" after confirmation.
- Out of scope: budgets, recurring spending, multi-currency.

### 5.4 Ideas vault

- Gallery layout of mini cards using CSS multi-column masonry.
- Each card has short text, a colour tag and a date.
- "+" creates a card. Tap to edit. Long-press or the menu deletes, with an undo toast.
- Simple text search across cards.

### 5.5 Wardrobe

- Three tabs: **Outfits**, **Hair**, **Accessories**.
- A live avatar preview sits beside the options.
- Outfits are complete sets: choosing one swaps top, bottom and shoes together.
- Hair offers a style list and a colour picker. Hair sprites are authored in neutral shading and tinted at load using an offscreen canvas, with results cached per colour.
- Choices save automatically.

### 5.6 Settings and data

- Export all data as one JSON file. Import replaces current data after confirmation and validation.
- Currency selection.
- Reset all data, behind a confirmation.

## 6. Architecture

### 6.1 Repository layout

```
/index.html
/style.css
/.nojekyll
/js
  main.js          boot, game loop, wiring
  world.js         room, props, collision, hotspots, rendering
  avatar.js        sprite layers, animation, tinting
  input.js         keyboard, pointer drag, tap to walk
  store.js         localStorage adapter, schema versioning, migrations, export/import
  panels/
    shell.js       open/close, focus trap, drag to dismiss
    tasks.js
    habits.js
    finance.js
    ideas.js
    wardrobe.js
    settings.js
  lib/
    dates.js       local date keys, week helpers
    money.js       cents formatting and parsing
    id.js          random ids
/assets
  assets.json      manifest of images, frames and hotspots
  *.png
/docs
  design.md
  adr/
/test
  *.test.js        node:test, pure logic only
```

### 6.2 Responsibilities

- **main.js** loads the manifest and images, creates the store, starts the loop and registers panels.
- **world.js** owns the prop list, collision rectangles and hotspot detection, and draws the scene. Props are data entries of the form `{ id, x, y, w, h, sprite, panel }`, so adding a prop requires one entry, one sprite and one panel function.
- **avatar.js** composites the layers, advances animation frames and caches tinted hair.
- **input.js** converts keyboard and pointer events into movement intents. It contains no game logic.
- **store.js** is the only module that touches localStorage. Panels call `store.get(module)` and `store.set(module, value)`.
- **panels/** modules render DOM and call the store. They never touch the canvas.

### 6.3 Rendering loop

`requestAnimationFrame` drives a time-based update. The canvas redraws only when the avatar moves, an animation is playing or a prop is highlighted, which saves battery when idle. The tab pauses the loop when hidden.

### 6.4 Panels

The panel shell provides a dialog with `role="dialog"`, a focus trap, return of focus to the originating hotspot on close, Escape to close, and drag-to-dismiss on touch. Panels render into the shell's body element and rebuild on state change. Panel code stays small, with each file targeting about 150 lines.

## 7. Data model

All records use string ids from `crypto.randomUUID()`. Dates are local `YYYY-MM-DD` strings. Money is integer cents.

### 7.1 Storage keys

| Key | Contents |
| --- | --- |
| `plr:meta` | `{ schemaVersion }` |
| `plr:avatar` | Avatar choices |
| `plr:tasks` | Boards and cards |
| `plr:habits` | Habit definitions and logs |
| `plr:spend` | Categories and entries |
| `plr:ideas` | Idea cards |
| `plr:settings` | Currency and preferences |

### 7.2 Shapes

```json
{
  "avatar": {
    "outfit": "set-01",
    "hair": { "style": "bob", "colour": "#3b2a2a" },
    "accessory": "ribbon"
  },
  "tasks": {
    "activeBoardId": "main",
    "boards": [
      { "id": "main", "name": "Main", "colour": "#f48fb1", "archived": false }
    ],
    "cards": [
      {
        "id": "…", "boardId": "main", "title": "Read paper",
        "status": "not_started", "due": "2026-12-24", "notes": "", "order": 0,
        "archived": false
      }
    ]
  },
  "habits": {
    "items": [
      {
        "id": "…", "name": "Water", "icon": "drop",
        "input": { "type": "dropdown", "options": ["1 L", "2 L", "3 L"], "unit": "", "target": "2 L" },
        "createdAt": "2026-12-20"
      }
    ],
    "logs": { "habitId": { "2026-12-20": "2 L" } }
  },
  "spend": {
    "categories": [ { "id": "food", "name": "Food", "order": 0 } ],
    "entries": [
      { "id": "…", "date": "2026-12-20", "cents": 850, "categoryId": "food", "remarks": "" }
    ]
  },
  "ideas": [
    { "id": "…", "text": "Hawker queue app", "colour": "yellow", "date": "2026-12-20" }
  ],
  "settings": { "currency": "SGD" }
}
```

Task `status` values are `not_started`, `in_progress`, `review` and `completed`. Habit `input.type` values are `check`, `number`, `radio`, `dropdown`, `text` and `hybrid`.

### 7.3 Versioning and migration

`store.js` reads `plr:meta.schemaVersion` on load and runs ordered migration functions until it reaches the current version. Import validates shape and version before replacing data. Corrupt or missing keys fall back to defaults without crashing.

## 8. Accessibility

- All hotspots are focusable buttons with accessible names.
- A list view provides a no-game path.
- Panels use dialog semantics, a focus trap and visible focus rings.
- Colour is never the only signal: overdue cards also show an icon and text.
- Contrast of text on panels meets WCAG AA.
- Reduced-motion preference is respected.
- Pointer targets are at least 44 × 44 CSS px on touch devices.

## 9. Responsive behaviour

- Desktop: canvas at 3×, panels as centred cards.
- Narrow screens: canvas at 2× or the largest integer scale that fits, panels as bottom sheets.
- Task columns scroll horizontally with snap on narrow screens.
- Touch drag uses Pointer Events, with `touch-action: none` on the canvas only.

## 10. Testing

- **Unit tests** with `node:test` for streak calculation, done rule evaluation, monthly totals by category, board operations (move, archive, restore), and store migration and import validation.
- **Manual checklist** before each release: walk with keys, drag and tap-to-walk, open every panel by mouse and by keyboard, create and switch boards, log each habit input type, add, edit and delete spending, export then import data, check on a phone, and check with reduced motion enabled.

## 11. Deployment

- The repository `sonyalow-smu611.github.io` is empty, so the app lives at its root. Pages serves `https://sonyalow-smu611.github.io/`.
- In repository settings, set Pages to deploy from branch `main`, folder `/ (root)`.
- Add an empty `.nojekyll` file so Pages serves files as-is.
- Local development: run `python3 -m http.server 8000` in the repository root and open `http://localhost:8000`. ES modules do not load from `file://`.
- The site is public. Visitors see their own empty state, and their data stays in their own browser.

## 12. Milestones

1. Room canvas with placeholder blocks and the avatar walking with arrow keys.
2. Drag and tap-to-walk, collision, and the empty corner.
3. Hotspots, panel shell, accessibility buttons and list view.
4. Task boards with board toggle.
5. Habit tracker with configurable input types.
6. Finance tracker with editable categories.
7. Ideas vault.
8. Wardrobe and layered sprites, including hair tinting.
9. Export and import, settings, polish, springs, mobile pass and reduced motion.
10. Replace placeholders with final art through the manifest.

## 13. Risks

| Risk | Mitigation |
| --- | --- |
| Data loss from clearing browser data | Export button, periodic reminder, schema versioning |
| Art takes longer than code | Placeholders first, manifest-driven swaps |
| Hand-written drag and focus handling is fiddly | Keep panel shell shared and small, test manually on touch |
| Code exceeds the thin budget | Soft cap of about 1,500 lines, revisit ADR 0001 if exceeded |
| Public URL mistaken for private | State clearly in the README and the settings panel that data is local only |

## 14. Open items

- Final sprite sheets and room art: to be drawn or recoloured from a licence-compatible base in Aseprite or Piskel. The manifest format is fixed by `assets.json`, and the art can follow.
- Pixel font choice, with licence confirmed for web embedding.
- Exact prop positions, to be tuned once real sprites exist.

## Appendix A: Asset manifest sketch

```json
{
  "room": { "src": "assets/room.png", "w": 416, "h": 304 },
  "props": [
    { "id": "desk", "src": "assets/desk.png", "tile": [1, 7, 6, 5], "panel": "tasks", "label": "Tasks" },
    { "id": "plants", "src": "assets/plants.png", "tile": [21, 8, 4, 4], "panel": "habits", "label": "Habits" },
    { "id": "piggy", "src": "assets/piggy.png", "tile": [1, 13, 4, 5], "panel": "finance", "label": "Finance" },
    { "id": "books", "src": "assets/books.png", "tile": [1, 1, 5, 5], "panel": "ideas", "label": "Ideas" },
    { "id": "wardrobe", "src": "assets/wardrobe.png", "tile": [21, 1, 4, 6], "panel": "wardrobe", "label": "Wardrobe" }
  ],
  "avatar": {
    "frame": [24, 40],
    "layers": ["body", "outfit", "hairBack", "hairFront", "accessory"]
  }
}
```
