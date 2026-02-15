# Printer Settings

The Settings page is accessible at any time from the header navigation — no login required.

## Selecting a printer

Under the **Printer** section, choose your Zebra printer from the **Available printers** dropdown. This lists all printers installed on your system. The selection is saved immediately.

If no printers are found, check that your printer is installed in Windows and try again.

![Printer selection](screenshots/printer-selection.png)
<!-- Screenshot needed: printer dropdown with a printer selected -->

## Printer mode

Choose how strips are separated after printing:

| Mode | Description |
|---|---|
| **Cutter** | Automatically cut each strip after printing. Requires a printer with a built-in cutter. |
| **Tear-off** | Leave strips connected so they can be torn off manually. |

The mode is saved immediately when changed.

## Print position adjustments

Fine-tune the vertical position of printed strips using two numeric fields:

- **Black mark adjustment** — Adjusts position when using black mark sensing (Cutter mode)
- **Tear-off adjustment** — Adjusts position in Tear-off mode

Values are in **dots**. At 203 DPI (standard for most Zebra printers), 8 dots is approximately 1mm.

- **Positive values** move the print position down
- **Negative values** move the print position up

Start with small adjustments (e.g., 5-10 dots) and print a sample strip to check alignment.

## Installing fonts

Click **Install fonts to printer** to transfer the required fonts to your Zebra printer's internal memory. This is typically only needed once when setting up a new printer.

The button is disabled until a printer is selected. During installation, the button shows **Installing fonts...**.

## Printing a sample strip

Use the sample strip section to verify your printer settings:

1. Select a **strip type** from the dropdown (Departure, Arrival, Blank, Half Left, Half Right)
2. Click **Print sample**
3. Check the printed output for correct alignment and content

If the sample doesn't align correctly, adjust the print position values and try again.
