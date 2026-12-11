# AAS Venue Navigator v6.2 (PWA)

Internal use only. Deploy only to an organization-approved HTTPS host with access control. GitHub Pages sites are public even when the repository is private, so anyone with the link can open the app and its drawings. Offline caching stores a copy on the device; use only approved devices.

## Deploy / update
1. Back up first: in the old version, ⋯ → *Backup all data (.json)*.
2. Replace `index.html` and `sw.js` in your GitHub Pages repo with the files in this folder. Keep `icons/` and `manifest.webmanifest`. index.html is about 36 MB, which is over GitHub's 25 MB browser-upload limit, so push it with GitHub Desktop or git.
3. On each iPad: open the app online, close all app windows, then reopen it. ⋯ → *About* should show v6.2. Update every device that uses shared sync: v6.1 does not understand the new statuses.

v6.1 data carries over: links, statuses, split lines, pins and shared sync.
- Old statuses are converted when they are read. For equipment: Cabled → In store; Installed, Tested or Delivered → Delivered. For network lines: Cabled → cabled and patched; Installed → also port active; Tested or Delivered → all checks done; Issue → issue flag.
- Links to Last-mile locations move to the Site location with the same name.
- Pins you put on the four removed cabin layouts move to the broadcast compound map.

## What changed in 6.2
- **Light and dark mode**: the ◐ / ☀︎ / ☾ button in the header. The app follows the device setting until you choose a mode, then remembers your choice.
- **Fix**: when the Requirements panel shows one location and you select another location, the panel now switches to the new location.
- **Removed**: site visit status and notes, Favourites, and the Last-mile drawing (it duplicated the Site sheet).
- **Search by Space**: a Space filter next to Area, limited to the spaces of the chosen area. The search box also finds spaces and service codes. The less-used filters are under *More filters*.
- **🔗 Spaces tab** (also ⋯ → *Spaces to connect*): every TEAP Area › Space in scope, marked as connected, partly connected or not connected. You can connect a space with a suggested location, *Pick on map*, *＋ Pin*, *＋ Add location* or *No location needed*. A matched “Name in drawing” or a link on a single line still wins over a space link.
- **Detail layouts**:
  - The broadcast compound uses the new connectivity map, which replaces the four cabin images.
  - The media tribunes are now their own location on Level 03 West, “MEDIA TRIBUNES (BLOCKS 301–303)”, and open the new MTR connectivity layout.
  - Both layouts have pins named after the TEAP spaces. TEAP lines in those spaces link to the pins automatically, as do the FOP spaces (behind goal, 16 m line, photographer positions, BRRA, benches). Lines whose space has no pin, such as Main Camera Platform, link to the media tribunes area.
  - On the floor plan, a dashed status box shows the status of requirements placed on a location's detail layout.
- **Statuses by item type**:
  - Equipment (EU / AV / Telco): Not started → In store (on site) → Delivered → Returned, or Cancelled.
  - Network, Wi-Fi and IPTV: Not started → In progress → Cabling completed → Tested – Issue / Completed, or Cancelled.
- **Network checks**: each network line has one-tap checks.
  - Wired lines and IPTV: Cabled, Patched, Port active, VLAN/IP ✓ and Speed ✓ (for IPTV the last two are IPTV VLAN ✓ and Picture OK).
  - Wi-Fi lines: AP in place, SSID live, VLAN/IP ✓ and Speed ✓.
  - The status follows the checks. *✓ All as per requirement* ticks everything, and *Validate* signs the line off with your name and the date. You can also record an *Issue* and a measured speed.
- **Expected service on every network line**: service code, VLAN, subnet, SSID, bandwidth and per-IP limit, taken from your services sheet. You can change the service on any line. ⋯ → *Network services* lists and edits the table (shared through sync) and shows the discrepancies found in the sheet.
- **Table**: the rows are labelled Area → ↳ Space → Line, with Expand all / Collapse all. *View → Network checklist* lets you tick checks straight in the table. *Export this view* now includes the checks, the validation and the service details.
- **Dashboard**: equipment and network are shown separately, with each network check counted (e.g. Patched 40/74) and the number of lines validated.
- **Excel export** (⋯ → Export status) adds the columns *Network checks*, *Validated* and *Network service*.

## Shared data via GitHub (optional)
GitHub Pages can't save anything, so shared data lives as files in a **separate private repository**:
1. Create a private repo, e.g. `aas-navigator-data` (an empty README is fine).
2. Each person creates a **fine-grained personal access token** (GitHub → Settings → Developer settings → Fine-grained tokens): Repository access = only that repo; Permissions → Contents = Read and write; set an expiry. Collaborators must be added to the repo first.
3. In the app: ⋯ → *Shared data (GitHub)* → enter name, owner, repo, branch `main`, folder `data`, token → *Save & connect*.
4. The app then reads and writes `data/state.json` (statuses, checks, links, pins, service edits), `data/teap.xlsx` (shared TEAP sheet) and `data/details/*` (layout images you added). Edits are merged entry by entry (newest wins).

The token is stored only on that device. Anyone holding a token for the repo can read and change the data.

## Tested
Tested in Chrome at desktop size and at iPad portrait size, in light and dark mode:
- migration from a v6.1 state (old statuses, a Last-mile link, a pin on a removed cabin layout);
- status flows for equipment and network lines, ticking checks in the table, and validation;
- the Spaces tab, the Space filter, the dashboard and both Excel exports;
- the new detail layouts.

Not tested on a physical iPad, in Safari/WebKit, or against the real GitHub API.
