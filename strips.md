# Viewing & Printing Strips

The Strips page is the main operational view, showing all received and printed flight strips.

## Received Strips

The top table shows strips as they arrive from vStrips. Each row displays:

| Column | Description |
|---|---|
| **Callsign** | Aircraft callsign (e.g., DAL123) |
| **Type** | Strip type (Departure, Arrival, Blank, Half Left, Half Right) |
| **Reprint** | Printer icon button to manually print the strip |

### Filtering

Use the filter controls above the table to narrow down strips:

- **Callsign filter** — Type to filter by callsign (case-insensitive, updates as you type)
- **Type filter** — Dropdown to show only a specific strip type, or "Any" for all

### Strip types

| Type | Description |
|---|---|
| Departure | Standard departure flight strip |
| Arrival | Standard arrival flight strip |
| Blank (Handwritten) | Blank strip for manual writing |
| Half Left (Handwritten) | Left-half blank strip |
| Half Right (Handwritten) | Right-half blank strip |

## Auto Printed Strips

The bottom table shows strips that have been automatically printed based on your facility autoprint rules. Same columns as the Received Strips table, without filters.

## Printing a strip

Click the **printer icon** in any row's Reprint column to send that strip to the printer. If printing fails, an error toast appears with details about what went wrong.

## Strip preview

Click anywhere on a strip row (except the print button) to open the **Strip Details Dialog**. This shows:

- A rendered preview image of the strip
- The callsign and strip type in the dialog title
- A **zoom toggle** to switch between normal and 2x magnified views
- A **close button** to dismiss the dialog

If the preview fails to render, an error message appears inline within the dialog.

![Strip preview dialog](screenshots/strip-preview.png)
<!-- Screenshot needed: strip details dialog with preview image -->
