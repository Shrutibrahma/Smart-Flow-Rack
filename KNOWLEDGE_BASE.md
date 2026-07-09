# Flow Rack Management — Knowledge Base

This document is the full record of the project: the problem, the people, every screen and flow, every design decision, and why each one was made. It exists so anyone picking this up later — including the eventual TouchGFX/STM32 implementation — doesn't have to re-derive decisions that were already made and reasoned through.

---

## 1. The problem

Novo runs a shop floor with **flow racks**: steel shelving where each lane holds one part, always in the same physical spot (nuts in Rack 1 Lane 1, bolts in Rack 1 Lane 2, screws in Rack 2 Lane 1, etc.). Two people interact with it:

- **Operator** — works at the rack building something, pulling parts from boxes as needed. When a box runs out, they need a fast way to flag it.
- **Material handler** (a.k.a. "runner") — walks the floor roughly once an hour, refilling whatever's flagged empty, and needs to know *what's* empty and *where* without walking the whole floor to check.

The ask: replace the "walk around and eyeball it" process with a touchscreen mounted at the rack that mirrors the physical layout in 2D, where marking something empty/refilled is a single tap, and the floor's overall status is readable from a distance.

## 2. Target hardware

**Riverdi SM-RVT101HVSNWC00-B V1.0A**
- 10.1" IPS capacitive touch panel, **1280×800** (WXGA)
- Controller: **ILI2132A** touch controller + **STM32H757XIH6** (dual-core M7/M4) *on the display module itself*
- This is a Riverdi **Smart Display** — the GUI runs standalone on the panel's own MCU (not driven by an external host's framebuffer), talking to a host system over UART/I2C if/when integration is needed
- Graphics framework: **TouchGFX**

This was confirmed mid-project by looking up the DigiKey listing and datasheet attributes rather than assumed.

**Brightness / sunlight readability — open item.** The user raised a concern (via an unrelated Accuview sunlight-readable-monitor page) about shop-floor glare. The RVT101's advertised nit rating was never pulled from its datasheet and compared against Accuview's sunlight-readable line (1000–2500 nits, vs. a typical 400–450 nit panel). If the screen ends up mounted somewhere with direct sun or strong glare, this is a **hardware** question, not something the UI alone can fix — flagged for follow-up before committing to this exact panel if that's a real risk.

## 3. Terminology and data model

Terminology went through a real revision, not just a naming pass — worth recording precisely because a fresh reader could easily rebuild the earlier (wrong) version.

**Final terminology:**

| Term | Meaning | Cap |
|---|---|---|
| **Rack** | A whole physical shelving unit. Multiple racks can share one screen (e.g. a screen mounted between two racks) | max 3 per screen, switchable via a toggle |
| **Row** | One horizontal shelf within a rack | max 2 per rack |
| **Location** | One named slot along a row (holds one part) | max 5 per row |
| **Boxes (Z)** | How many boxes normally sit at a location — the capacity | max 6 per location |
| **Count** | How many boxes are actually there right now (≤ Z) | — |

Earlier iterations used **X/Y/Z coordinate language** (Location = X, Row = Y, boxes = Z) surfaced directly in the UI (e.g. a tile labeled "Y1 · X2"). This was **deliberately removed**: rows kept their coordinate word informally ("Row" instead of "Y"), but locations dropped X-numbering entirely in favor of a real name typed in during setup (e.g. "Screws", "Nuts") — because a bare coordinate means nothing to someone glancing at the shelf; a name does. Individual **boxes within a location are never numbered or named** — only the aggregate count matters, since the physical boxes are interchangeable.

**Data model (as implemented in the mockup):**

```js
racks = {
  A: {
    id: 'A',
    rows: [
      { y: 1, locations: [ { x: 1, name: 'Screws', z: 3, count: 3 }, ... ] },
      { y: 2, locations: [ ... ] }
    ]
  },
  B: { ... },
  C: { ... }
}
activeRack: 'A'                       // which rack's grid is currently displayed
pendingAudit: { 'A-1-1': true, ... }  // keys are `${rackId}-${y}-${x}`, present = needs material-handler confirmation
editMode: false                        // whether tapping a location opens the qty popup or the structural edit modal
```

`x` is still tracked internally (it's how the wizard and audit logic address a specific location) — it's just no longer shown to the user. The audit modal and edit modal both address locations by **name**, not coordinate, in their user-facing text.

## 4. Roles and the audit workflow

The **operator** and **material handler** use the same screen at different times, but have different jobs on it:

- **Operator**: taps a location, decreases the count as boxes are used. Doesn't need to name anything or configure the layout.
- **Material handler**: does the setup wizard, refills (taps a location, increases the count), and periodically **audits** — visually confirms the screen matches physical reality.

**Audit is the accuracy-check loop.** Rationale: taps can be mis-hit, a box can be moved without updating the screen, counts can drift from reality over a shift. Rather than trusting every tap silently forever, any change queues an audit item:

1. Any quantity change (via the qty popup, either direction) marks that location **pending** — a small yellow dot appears on the tile, and the header's **Audit** button turns solid yellow and glows, showing a live count (`Audit (3)`).
2. Tapping Audit opens a one-at-a-time queue: *"Does Screws in Row 2 have 4 boxes?"*
3. **"Yes, matches"** clears that item and advances to the next.
4. **"Doesn't match"** reveals a dial to correct the count on the spot, then **"Save & confirm"** applies the fix and advances.
5. Once the queue is empty, the modal closes and the Audit button goes quiet again.

The question text was deliberately switched from coordinate-based ("Location 2, Row 2") to name-based ("Screws in Row 2") once locations were named — it reads like something a person would actually ask out loud.

## 5. Screens and flows

### 5.1 Setup wizard (first boot, or after Reset)

Runs as a strict linear sequence with Back support at every step:

1. **Racks on this screen?** — dial, 1–3. ("If this screen sits between two or three racks, add them all here — you'll switch between them with a toggle.")
2. For each rack: **Rows in Rack {letter}?** — dial, 1–2.
3. For each row: **Locations in this row?** — dial, 1–5.
4. For each location: **Name this location** (text field, e.g. "Screws") + **Boxes here (Z)** (dial, 0–6). If left blank, falls back to "Location {x}" rather than blocking progress.
5. Repeats through every row of every rack, then every rack, in order. The very last location's "Next" button becomes **"Build grid"**.

Design intent: **only step 4 needs a keyboard.** Every other input (rack count, row count, location count, box count) is a dial — a big number with − / + buttons — specifically so the rest of the wizard needs no on-screen keyboard widget at all in the eventual TouchGFX build. Naming was originally cut entirely (see §6) and later reinstated as the one deliberate exception.

### 5.2 Main operating screen

- **Header**: brand mark, live clock, **Audit** button (neutral until something's pending), and an "N empty" chip that's red while `N > 0` and green at zero.
- **Rack toggle**: pill buttons ("Rack A" / "Rack B" / "Rack C"), rendered **only if more than one rack is configured** — a single-rack setup never shows a toggle at all.
- **Floor**: one row-band per row. Each band has a rail on the left (row number) and a "shelf" (styled steel background) holding that row's location tiles left to right.
- **Location tile**: bin icons (blue tote graphics, one per box up to capacity — solid for boxes present, dashed outline for the rest) plus one line of text: `{Name} – {count} boxes`. The whole tile is the tap target.
- **Footer**: color legend, **Edit layout**, **Reset layout**.
- **Screen edge (the "Andon frame")**: the outer border of the whole screen — a few pixels inside the physical bezel — is a persistent status light for the *currently displayed rack*: green if every location is full, amber if anything is running low, red (slow pulse) if anything is empty. Readable from across the shop floor without reading a single tile.

### 5.3 Quantity popup (tap a location, normal mode)

Replaces what used to be persistent +/− buttons sitting on every tile. Tapping a location opens a popup: name, row context, a big count with − / + dial controls, a capacity note ("of 4 boxes"), and a ✕ close button. Every tap updates the count immediately (no separate "save"), marks the location pending-audit, and live-updates the header chip and the screen-edge frame color even while the popup is open.

### 5.4 Edit mode (footer "Edit layout")

A **lighter-weight alternative to Reset** for small corrections. Toggling it on changes what tapping a location does: instead of the quantity popup, it opens a structural edit modal (rename the location, change its box capacity). The button relabels to **"Done editing"** while active.

Deliberately scoped narrow: **Edit can only rename and change capacity.** Adding or removing a row, a location, or a whole rack is *not* available in Edit — that still requires a full **Reset**. This was an explicit choice (offered as a fork — "full structural editing" vs. "rename & capacity only" — and "lighter" was chosen both times it came up) to keep Edit mode simple to build and to reason about, rather than re-implementing the whole wizard as an in-place editor.

### 5.5 Reset

Footer **Reset layout** button. If a layout already exists, shows a confirm-discard modal first ("This discards every rack, row, location, name, and box count.") before wiping state and restarting the setup wizard from step 1 — a deliberate guard against an accidental full wipe, consistent with treating destructive actions carefully.

## 6. Design decisions and the reasoning behind them

This section exists specifically to capture *why*, since several of these were reversed once mid-project — a future reader (or future me) should not "fix" them back to the earlier version without knowing this history.

- **Coordinate-only locations → named locations.** Originally locations were addressed purely by X/Y and had no name, on the theory that the physical rack already carries a printed label so the screen didn't need to duplicate it. This was reversed: the user wanted actual names ("Screws", "Nuts") typed in during setup and shown on the tile, because a bare coordinate is meaningless at a glance — a name is not. Individual boxes still aren't named/numbered; only the location is.

- **Dark theme → light theme.** The first few passes used a dark HMI-style theme (common convention for industrial screens, reduces glare from the screen itself). This was reversed after the user raised shop-floor brightness/glare as a real concern: a **light** UI holds up better against strong ambient light washing out the screen than a dark one does, so the theme flip was a legibility decision, not just a cosmetic one.

- **Palette and typography pulled from Accuview's real site, not invented.** The user pointed at an unrelated Accuview page (about sunlight-readable monitors) and asked for "those colors/fonts/layout on ours." Rather than eyeballing it, the actual theme CSS was fetched from Accuview's live site: navy (`#25284c`-family) for chrome, orange (`#e2701f`/`#e46e12`) for primary actions, blue (`#2f93bd`) as a secondary accent, and their real typefaces — **Exo 2** (headings/numbers) and **Roboto** (body), plus **Roboto Mono** for tabular data (counts, clock) to match the family. Fonts are embedded as base64 `@font-face` data URIs directly in the HTML rather than linked, specifically so they render correctly instead of silently falling back to a system font if opened without network access.

- **Screen-edge "Andon frame."** Modeled directly on real manufacturing **Andon** signal conventions (a red/yellow/green light visible from across a work area meaning "there's a problem here"). The whole screen border does this job instead of a separate indicator light, so overall floor status is readable without approaching the screen.

- **Bin and shelf visuals matched to an actual photo of the Novo rack.** The user shared a photo of the physical shelving: grey aluminum shelf frame, blue plastic tote bins, green plastic label-clip hardware clipped to a rail. The mockup's shelf background was restyled as brushed aluminum with a rail bar across the top, and the bin icons redrawn as blue totes with a lip/rim and a center rib line to match. A colored "status clip" (styled after the green label-clip hardware, recolored per status) was tried first and then **removed** in favor of coloring the whole tile — see next point.

- **Status signal moved from a small accent to the whole tile.** Initially only a small clip/border accent carried red/amber/green status. Feedback was that low-contrast/small accents were hard to see ("grey on black, I can barely see it"), so the whole location tile now fills amber or red when it needs attention. A fully-stocked location deliberately stays **neutral** (white/steel) rather than also being colored green — the compromise reached was a **green border only** on full tiles, so color always means "something needs a look," not decoration for its own sake.

- **Persistent +/− on every tile → tap-to-open popup.** As tiles grew (bigger bins, one-line label, no more coordinate code), keeping live +/− buttons on every tile made them cramped and caused text to clip. Moving the count control into a popup (opened by tapping the tile) let the tile itself simplify to just "what is it, how many," while the actual adjustment gets a full-size popup with big dial controls.

- **Multi-rack toggle kept deliberately minimal.** When the idea of one screen serving more than one physical rack came up, the explicit instruction was "don't give too many options, just a toggle." Implemented as plain pill buttons, and — importantly — **the toggle doesn't render at all** when only one rack is configured, so a single-rack setup never sees the extra control.

- **Square-bottomed bins.** Purely a fidelity request — the original bin icon had rounded bottom corners; the real bins in the photo don't, so the icon was squared off to match.

- **Wizard is dial-first, keyboard-last.** Every numeric setup question (rack count, row count, location count, box count) is a dial control, not a typed number — minimizing how often a virtual keyboard needs to appear on a touchscreen. Naming a location is the sole exception, added back deliberately once real names were requested.

## 7. Constraints (all intentional, not technical limits)

| Constraint | Value | Why |
|---|---|---|
| Racks per screen | max 3 | Matches "a screen might sit between two or three racks"; kept small so the toggle stays "just a toggle," not a menu |
| Rows per rack | max 2 | Matches the described physical rack shape |
| Locations per row | max 5 | Matches the described physical rack shape |
| Boxes (Z) per location | max 6 | A location realistically holds a small number of boxes of the same part |

These are UI dial caps in the mockup, easy to raise later if the real racks turn out bigger — they were chosen to match what was described, not a hardware or framework limitation.

## 8. Version history (what changed, in order)

1. **v1 — basic grid.** 2D grid mirroring rack/lane layout, binary full/empty per box, dark theme.
2. **v2 — configurable + counted.** Reset-driven setup wizard asking rack/lane counts; boxes per lane became a real count (not binary) with +/− and capacity "pips."
3. **v3 — per-rack lane counts, naming.** Rows (then called racks) could have different lane counts; lanes could be named during setup.
4. **v4 — Accuview palette, light theme, Andon frame.** Full visual reskin sourced from Accuview's real site; switched dark → light for glare legibility; added the screen-edge status frame.
5. **v5 — Rack/Row/Location/Z model, audit, bin icons.** Full terminology rework introducing the Rack (physical unit) level and multi-rack toggle; added the material-handler audit workflow; replaced dot/fraction display with bin icons. Location naming was **removed** at this stage (coordinate-only).
6. **v6 — matched to the physical rack photo.** Shelf restyled as brushed aluminum with a rail; bins redrawn as blue totes; added a colored "status clip" modeled on the rack's real label-clip hardware.
7. **v7 (current) — whole-tile status, popups, naming restored.** Removed the status clip in favor of whole-tile color; fixed a text-cutoff bug by simplifying the tile; dropped X/Y coordinate language for plain "Row 1/2"; **brought location naming back**, now required at setup; replaced persistent +/− with a tap-to-open quantity popup; squared off the bins; increased type/bin sizing to fill dead space; added the lighter-scope Edit mode alongside Reset.

## 9. Open items for the real TouchGFX/STM32 build

- **Confirm the RVT101's actual brightness spec** against the shop floor's lighting before committing to it, per §2.
- **Persistence.** The mockup is stateless (an in-memory JS object, lost on refresh). The real firmware needs to decide how rack/row/location config and live counts survive a power cycle — almost certainly onboard flash on the STM32H757, but the exact mechanism (raw sector, a small filesystem, etc.) isn't decided.
- **Variable-size grids in TouchGFX.** TouchGFX Designer's canvas assumes fixed layouts; a runtime-variable N-rack × N-row × N-location grid should be built with TouchGFX's **Repeater** widget (a container purpose-built for a runtime-variable number of repeated items bound to a data model), not hand-placed widgets.
- **No connectivity/backend designed yet.** Everything here is a single self-contained screen. If a supervisor dashboard, multiple synced screens, or logging/reporting is ever needed, none of that has been designed — current scope is strictly the one on-rack touchscreen.
- **On-screen keyboard.** Only the location-naming step needs one. Worth deciding early whether TouchGFX's virtual keyboard widget is used as-is or a lighter custom keypad is built, since it's the one interaction that breaks the "dial-only" pattern used everywhere else.

## 10. What this repo is (and isn't)

`flow-rack-ui-demo.html` is a **self-contained interactive mockup** — plain HTML/CSS/JS, no build step, no framework, no dependencies, fonts embedded — built to validate the UX and visual design before writing any TouchGFX/C++ firmware. It is not the production implementation and doesn't talk to any hardware. Its job is to be something that can be handed to someone, opened in a browser, tapped through, and agreed on before the real embedded build starts.
