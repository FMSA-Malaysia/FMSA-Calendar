# FMSA Calendar

Interactive FMSA events calendar, November 2026 – December 2027.

Events load live from the Google Sheet **FMSA Calendar 2027** (tab `Events`).
Edit the sheet, refresh the page, and the calendar updates. If the sheet can't
be reached, the page shows a saved copy of the events from 1 Dec 2026.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole calendar: layout, styles and code |
| `fmsa-logo.png` | Logo shown in the header |
| `favicon.png` | Browser tab and home-screen icon |

## Publish on GitHub Pages

1. Create a new public repository on github.com, e.g. `fmsa-calendar`.
2. **Add file → Upload files**, drag in the three files, then **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → **Save**.
4. After a minute or two the site is live at
   `https://<your-username>.github.io/fmsa-calendar/`

## Adding events

Add a row to the `Events` tab of the sheet:

| Column | Example | Notes |
|---|---|---|
| Title | FMSA Roadshow 1 | Required |
| Type | Roadshow | Conference, Roadshow, AGM, CME, Council meeting, Other |
| Start date | 2027-03-20 | yyyy-mm-dd |
| End date | 2027-03-20 | Same as start for one-day events |
| Status | Tentative | Confirmed or Tentative |
| Venue | Penang | Optional |
| Organiser | FMS Penang | Optional |
| Notes | … | Optional |

The sheet must stay viewable by **anyone with the link** for the page to read it.

## Changing settings

The sheet ID, tab name and months shown are at the top of the `<script>`
section in `index.html` (`SHEET_ID`, `SHEET_TAB`, `PERIODS`).
