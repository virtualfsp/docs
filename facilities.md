# Facilities Configuration

The Facilities page controls which facilities you subscribe to and how strips are automatically printed for each one.

## Initial setup

The first time you visit this page (with no existing subscriptions), you're in **initial setup mode**. Select your facilities, configure your autoprint rules, then click **Start** to apply everything at once.

![Initial setup](screenshots/facilities-initial.png)
<!-- Screenshot needed: facilities page in initial setup mode -->

## Subscribing to facilities

Each available facility is listed with a checkbox. Check the box to subscribe — this tells vFSP to receive strip data from that facility.

When you subscribe to a facility, its configuration options expand below.

## Autoprint rules

For each subscribed facility, you can configure two categories of automatic printing:

### Print when strip arrives in vNAS printer

These options trigger a print when a strip first appears:

- **Departure strips** — Print departure flight strips automatically
- **Arrival strips** — Print arrival flight strips automatically (only shown if the facility supports arrival strips)

### Print when strip added to bay

Each facility has one or more bays (e.g., "Bay 1", "Bay 2"). Enable a bay to automatically print strips when they're assigned to that bay.

## Modifying existing configuration

After your initial setup, returning to the Facilities page puts you in **modification mode**. You can:

- Subscribe to new facilities
- Unsubscribe from existing facilities
- Change autoprint rules for any subscribed facility

Visual indicators show what's changed:

| Indicator | Meaning |
|---|---|
| **(new)** (green) | Newly subscribed facility |
| **(modified)** (amber) | Changed configuration on existing subscription |
| **(will unsubscribe)** (red) | Facility will be removed on save |

Click **Save Changes** to apply your modifications. Use **Back to Strips** to return without saving.

## No active session warning

If no active vNAS session is found (you may not be logged in as a controller), an amber banner appears:

> No active session found. You may need to log in to VATSIM as a controller to receive flight strips.

You can still configure facilities — the settings will apply once a session becomes active.
