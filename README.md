# Flow Rack Management — Novo

A touchscreen inventory board for a shop-floor flow rack. It mirrors the physical rack layout on screen so an **operator** can mark a location empty and a **material handler** can confirm refills and audit accuracy — no scanner, no paperwork, one screen mounted at the rack.

Target hardware: **Riverdi SM-RVT101HVSNWC00-B** (10.1", 1280×800 IPS capacitive touch, onboard STM32H757XIH6 running **TouchGFX**).

## What's in this repo

| File | What it is |
|---|---|
| [`flow-rack-ui-demo.html`](flow-rack-ui-demo.html) | Self-contained interactive mockup of the operator screen. Fonts are embedded — double-click to open in any browser, no server or build step needed. This is a **design/UX reference**, not the production firmware. |
| [`KNOWLEDGE_BASE.md`](KNOWLEDGE_BASE.md) | Full record of the product: terminology, data model, every screen and flow, every design decision and *why* it was made, constraints, and open items for the real TouchGFX build. |

## Quick start

Open `flow-rack-ui-demo.html` in a browser. First run drops you into the setup wizard:

1. How many racks share this screen? (up to 3, toggle between them later)
2. How many rows in each rack? (up to 2)
3. How many locations in each row? (up to 5)
4. Name each location and set how many boxes it holds (Z)

Then the board is live — tap a location to open its quantity popup, use **Edit layout** for quick renames/capacity fixes, **Reset layout** to start over, and watch the **Audit** button light up yellow whenever something's changed and needs a material-handler confirmation.

For the full "why" behind every one of those decisions, see [`KNOWLEDGE_BASE.md`](KNOWLEDGE_BASE.md).
