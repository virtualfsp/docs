# Connecting to vStrips

After authenticating with VATSIM, you need to connect to the vStrips system to receive flight strip data.

## Environment selection

Before connecting, choose your environment from the dropdown:

| Environment | Use case |
|---|---|
| **Live** | Real VATSIM network traffic (default) |
| **Sweatbox 1** | Training/testing environment |
| **Sweatbox 2** | Training/testing environment |

## Connecting

Click **Connect to vStrips** to initiate the connection. The button changes to **Connecting...** while the process runs.

The connection flow:

1. Verifies your authentication token is still valid
2. Fetches a vNAS-specific token
3. Establishes a connection to the vStrips backend
4. Attempts to join an active session

![Connect page](screenshots/connect-page.png)
<!-- Screenshot needed: connect page with environment dropdown and button -->

## After connecting

On successful connection, you're redirected to the **Facilities** page to configure your autoprint settings.

If no active sessions are found (e.g., you're not logged in as a controller on the network), the app still connects and redirects to Facilities — you can set up your configuration and strips will start arriving once a session becomes active.

## Connection status

The header's right side shows your connection state:

- **Gray dot + "Disconnected"** — Not connected. Click to go to the Connect page.
- **Green dot + environment name** (e.g., "Live") — Connected and receiving data.

## Disconnecting

Click the red **Disconnect** button in the header to disconnect from vStrips. This stops all strip data flow and returns you to the Connect page.
