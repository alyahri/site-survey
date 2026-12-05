# AAS Venue Navigator v6.1 (PWA)

Internal use only. Deploy only to an organization-approved HTTPS host with access control. GitHub Pages sites are public even when the repository is private, so anyone with the link can open the app and its drawings. Offline caching stores a copy on the device; use only approved devices.

## Deploy / update
1. Replace `index.html` and `sw.js` on your GitHub Pages repo with the files in this folder. Keep `icons/` and `manifest.webmanifest`.
2. On the iPad: open the app online, close all app windows, reopen. v6.0 data (links, statuses, pins, notes) is carried over automatically, including renamed locations (STC 1–4, TRP1–4).

## New in 6.1
- Fixes: hiding the Locations sidebar; level chips now switch the drawing; "With requirements" also lists the requirement spaces that still need a location; STC 1–4 and TRP1–4 are named individually.
- **Table tab**: totals by Area › Space, Location, Level, Category, Item, FA, Domain or Status, with expandable lines, a totals row, Item × Level pivots (Qty / NW / Remaining) and *Export this view*.
- **Lines on several locations**: one TEAP line can be split over several locations with a quantity per location and its own status (e.g. "STC 1-4" 16 ports → 4 per STC; "Team Benches" → Team Bench A + B). Use *＋ Add location* on a requirement card.
- **Original TEAP workbook accepted as-is**: ⋯ → Import reads the *IT Requirements* sheet, filters venue AAS, and keeps all existing matches by requirement ID. Lines without "Name in drawing" are matched by space name where possible.
- **Scope**: ⋯ → Scope hides categories (e.g. SIM_Telco, FIFA devices) and zero-quantity lines from the map, dashboard, link check and table. Per-line *No location needed* is also available.
- **Detail layouts (📐)**: 7 built-in layouts (FOP connectivity, media tribune, broadcast compound, FTI equipment room, VOR, HEI operations room, connected ball/FTI office). Each opens as its own zoomable sheet attached to a drawing location; you can drop pins on it and link requirements to them. The FOP layout already has pins for the benches, BRRA, behind-goal, 16 m line and photo positions. Add your own with *＋ Detail layout* on any location.
- **Shared data (GitHub)**: see below.

## Shared data via GitHub (optional)
GitHub Pages can't save anything, so shared data lives as files in a **separate private repository**:
1. Create a private repo, e.g. `aas-navigator-data` (an empty README is fine).
2. Each person creates a **fine-grained personal access token** (GitHub → Settings → Developer settings → Fine-grained tokens): Repository access = only that repo; Permissions → Contents = Read and write; set an expiry. Collaborators must be added to the repo first.
3. In the app: ⋯ → *Shared data (GitHub)* → enter name, owner, repo, branch `main`, folder `data`, token → *Save & connect*.
4. The app then reads/writes `data/state.json` (statuses, links, pins, notes), `data/teap.xlsx` (shared TEAP sheet) and `data/details/*` (your added layout images). It syncs on open, every 2 minutes, and a few seconds after each change; the ☁︎ chip shows status (tap it to sync now). Edits are merged entry by entry (newest wins), so two people can work at the same time.

The token is stored only on that device. Anyone holding a token for the repo can read and change the data.

## Tested
Chrome desktop and iPad viewports: migration from v6.0, import of the original FIC26_IT_Requirements.xlsx, split lines, table/pivot/export, detail layouts, directions from FOP pins, and two-device sync against a mock GitHub API. Not tested on a physical iPad, in Safari/WebKit, or against the real GitHub API.
