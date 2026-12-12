# AAS Venue Navigator v6.3 (PWA)

Internal use only. Deploy only to an organization-approved HTTPS host with access control. GitHub Pages sites are public even when the repository is private, so anyone with the link can open the app and its drawings. Offline caching stores a copy on the device; use only approved devices.

## Deploy / update
1. Back up first: ⋯ → *Backup all data (.json)*.
2. Replace `index.html` and `sw.js` in your GitHub Pages repo. Keep `icons/` and `manifest.webmanifest`. index.html is about 34 MB, which is over GitHub's 25 MB browser-upload limit, so push it with GitHub Desktop or git.
3. On each iPad: open the app online, close all app windows, then reopen it. ⋯ → *About* should show v6.3. Update every device that uses shared sync at the same time.

v6.2 data carries over unchanged. Network lines that were at "Cabling completed" now show "In progress" with Cabled and Patched switched on. Lines that were "Tested – Issue" keep a red **Issue** flag.

## What changed in 6.3
- **Printers**: status and quantity received, the period from TEAP, a *Network printer* switch (on when TEAP has a network drop), *Connected* and *Pingable* switches, an IP address box, and pull-out: *Collected* with the quantity collected.
- **TVs**: a standalone TV keeps the equipment statuses and gets an *In place* switch. IPTV gets *In place*, *Port configured* and *Picture OK*.
- **Laptops, barcode scanners, monitors and tablets**: no change.
- **Network ports and Wi-Fi**: the checks are now switches. The status is only *Not started*, *In progress* or *Completed*, and follows the switches. *Issue* is a separate red flag. The measured-speed box is removed.
- **Network info**: each line shows only the network name, subnet, gateway, bandwidth and limit per IP. Gateways come from the provisioned VLAN sheet. ⋯ → *Network services* lists and edits these values.
- **Drawings cropped**: each level opens on the drawing itself. The page margins, key, title block and level pictogram are hidden.
- **3D view**: the old stacked layers are replaced by a real 3D model of **one level at a time**. Choose the level with the level buttons on the right.
  - Walls are raised from the drawing. The seating bowl slopes down to the pitch, with the seats tinted red.
  - The media tribune on Level 03 West has rows of white desks with chairs.
  - Coloured boxes show requirement status, and labels appear as you zoom in.
  - Tap a label to open its card. A planned route shows as a red line.
  - The buttons along the top are: 3D view, Top view, Labels, Status, wall height, and 2D drawing.
- **Fix**: in dark mode the floating panels (location card, map buttons) had no background. They are solid again.

Heights are approximate: the drawings carry no level heights, so each level uses a typical floor-to-floor height.

## Shared data via GitHub (optional)
GitHub Pages can't save anything, so shared data lives as files in a **separate private repository**:
1. Create a private repo, e.g. `aas-navigator-data`.
2. Each person creates a **fine-grained personal access token**: Repository access = only that repo; Contents = Read and write; set an expiry.
3. In the app: ⋯ → *Shared data (GitHub)* → name, owner, repo, branch `main`, folder `data`, token → *Save & connect*.

The token is stored only on that device. Anyone holding a token for the repo can read and change the data.

## Tested
Tested in Chrome at desktop and iPad sizes, in light and dark mode:
- printer, TV, IPTV, port and Wi-Fi cards, and the status flows;
- the network checklist and the network services table;
- cropped drawings;
- the 3D model on B2, L00, L02W and L03W, with a route.

Not tested on a physical iPad or in Safari. The 3D model is the heaviest part: if an older iPad struggles, lower the wall height or use Top view.
