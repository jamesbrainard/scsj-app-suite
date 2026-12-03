# SCSJ App Suite

A small set of self-contained, single-file browser tools built for running service-learning programs at Creighton University's Schlegel Center for Service & Justice. Everything runs entirely client-side. No server, and no data ever leaves the browser.

Open [index.html](index.html) at [jamesbrainard.github.io/scsj-app-suite](jamesbrainard.github.io/scsj-app-suite) for a landing page linking to all the tools, or open any tool directly.

![SCSJ App Suite landing page](img/scsj_landing_page.png)

## Tools

- **[Schedule Planner](schedule-planner.html):** One page with two tabs for the coordinator schedules workbook (a tab per person):
  - *Schedules* — the person typing up everyone's schedules opens the workbook (or starts a new one), paints each week, and saves, a few at a time across shifts. In Chrome or Edge, Save writes back into the workbook that was opened; other browsers download an updated copy. The finished workbook goes on SharePoint.
  - *Find a time* — anyone downloads the latest workbook from SharePoint, opens it, and sees when two or more people are free. It only reads the workbook, so there's nothing to save or upload afterwards and many people can use it at once.

  It reads three workbook layouts and picks the right one automatically: a weekly grid tab per person (merged, colored blocks), a list tab per person (rows of Name, Day, Start, End, Type), or everyone's rows on a single tab (Person, Day, Start, End, Type, Note, with or without a header row). Saving always writes the weekly-grid layout; a list-style workbook is saved as a new file rather than over the original. Saved workbooks use four categories: Classes/Busy (blue), LCE Time (green), Meetings (orange) and Other (no fill). The Schedules paint buttons Class, Site, Planning and Other save as those four, and other workbooks' categories are filed into them when opened.

  Replaces the old Schedule Builder and Meeting Finder, whose pages now redirect here. Opening and saving workbooks loads [ExcelJS](https://github.com/exceljs/exceljs) from a CDN, so that step needs an internet connection.
- **[Service Report Builder](service-report-builder.html):** Turn GivePulse CSV exports into clean, ready-to-hand-off reports.
- **[Mail Merge](mail-merge.html):** Merge a spreadsheet into a page-per-record document, and export straight to PDF.
- **[Conflict Styles Assessment](conflict-styles-assessment.html):** A 30-question forced-choice quiz mapping tendencies across five conflict-handling styles, with strengths and challenges for each.
- **[QR Code Generator](qr-code-generator.html):** Turn any link or text into a scannable QR code you can save as a PNG.

## Usage

Each tool is a standalone HTML file. Open it directly in a browser (double-click, or serve the folder with any static file server) — no installation or dependencies required.

## Adding a new tool

Add an entry to the `APPS` array in [index.html](index.html) (title, category, description, href, accent color, icon) and drop the new tool's HTML file alongside the others. The landing page grid and tool count update automatically.

## License

See [LICENSE](LICENSE).