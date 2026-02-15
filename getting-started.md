# Getting Started

## System requirements

- **OS:** Windows (required for Zebra printer driver support)
- **Printer:** Zebra thermal printer (e.g., ZD421t, ZD621t) connected and installed as a Windows printer
- **Network:** Internet connection for VATSIM authentication and vStrips data

## Download & install

Download the latest vFSP installer from the [GitHub releases page](https://github.com/virtualfsp/vnas-printer/releases). Run the installer and follow the prompts.

vFSP will check for updates automatically on launch and prompt you to install them when available.

## First-time setup

After installing, the general workflow is:

1. **Select your printer** — Go to **Settings** and choose your Zebra printer from the dropdown. This is available immediately without logging in.

2. **Install fonts** — On the Settings page, click **Install fonts to printer**. This transfers the required fonts to the printer's internal memory. You only need to do this once per printer.

3. **Print a sample strip** — Use the sample strip section on the Settings page to verify everything prints correctly. Adjust print position settings if needed.

4. **Log in** — Click **Login with VATSIM** in the header to authenticate with your VATSIM account.

5. **Connect to vStrips** — Choose your environment (Live, Sweatbox 1, or Sweatbox 2) and click **Connect to vStrips**.

6. **Configure facilities** — Select which facilities to subscribe to and set your autoprint rules (which strip types to print, which bays to monitor).

7. **Start controlling** — Strips will print automatically based on your configuration. You can also manually reprint any strip from the Strips page.

![First-time setup flow](screenshots/setup-flow.png)
<!-- Screenshot needed: annotated walkthrough of the setup steps -->
