# Troubleshooting

## Authentication issues

| Error | Cause & solution |
|---|---|
| "Authentication expired. Please log in again." | Your VATSIM token could not be refreshed. Click **Login with VATSIM** to re-authenticate. |
| "Failed to receive authentication token" | The OAuth flow didn't complete. Try logging in again. Check that your browser opened the VATSIM login page. |
| "Failed to fetch vNAS token" | vNAS token exchange failed. This may be a temporary server issue — wait a moment and try again. |
| "No authentication token available." | Token was lost unexpectedly. Log in again. |

## Connection issues

| Error | Cause & solution |
|---|---|
| "Already connected to vStrips" | You're already connected. If the UI seems stuck, try disconnecting and reconnecting. |
| "No active sessions found." | You need to be logged in as a controller on the VATSIM network. Open your controller client and connect first. |
| "Not connected to vStrips" | The connection was lost. Return to the Connect page and reconnect. |
| "Connection error: ..." | A network-level error. Check your internet connection and try again. |

## Printing issues

| Error | Cause & solution |
|---|---|
| "No printer selected. Please select a printer in Settings." | Go to **Settings** and choose a printer from the dropdown. |
| "Printer not found: [name]" | The selected printer is no longer available. It may have been disconnected or renamed. Select a different printer in Settings. |
| "Printing failed: ..." | The print job was sent but the printer reported an error. Check the printer's status (paper loaded, no jams, powered on). |
| "Template error: ..." | An internal error generating the strip. Try reprinting. If it persists, this may be a bug. |

## Font installation issues

| Error | Cause & solution |
|---|---|
| "Failed to transfer font ..." | The font file couldn't be sent to the printer. Check that the printer is connected, powered on, and not in an error state. Try again. |
| "Failed to delete font ..." | Couldn't remove an old font from the printer before reinstalling. The printer may be busy. Try again after a moment. |

## Facility configuration issues

| Error | Cause & solution |
|---|---|
| "Failed to fetch configuration: ..." | Couldn't load facility data from vNAS. Check your connection and try refreshing the page. |
| "Failed to subscribe to [facility]" | The subscription request failed. Try saving again. |
| "Failed to unsubscribe from [facility]" | The unsubscribe request failed. Try saving again. |

## General tips

- **Printer not printing at all?** Make sure you've selected a printer in Settings and that fonts have been installed at least once.
- **Strips not arriving?** Verify you're connected to vStrips (green indicator in header), have configured at least one facility, and are logged in as a controller on the network.
- **Print alignment off?** Adjust the black mark or tear-off position values in Settings. Small changes (5-10 dots) are usually sufficient.
- **App feels stuck?** Try disconnecting and reconnecting to vStrips. If the app is unresponsive, close and reopen it.
