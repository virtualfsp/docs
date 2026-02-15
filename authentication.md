# VATSIM Authentication

vFSP uses VATSIM OAuth to verify your identity and authorize access to the vNAS vStrips system.

## Logging in

Click **Login with VATSIM** in the top-left corner of the header. This opens a browser window where you authenticate with your VATSIM credentials. Once complete, the app receives your token and displays your CID in the header.

![Login button in header](screenshots/login-button.png)
<!-- Screenshot needed: header showing the Login with VATSIM button -->

## CID display

After logging in, the header shows **CID: [your number]** in place of the login button, confirming you're authenticated.

![CID display](screenshots/cid-display.png)
<!-- Screenshot needed: header showing CID after login -->

## Token refresh

Your authentication token has a limited lifespan. vFSP automatically refreshes it in the background when needed. If the refresh fails (e.g., after a long period offline), you'll see an error toast and be redirected to log in again.

## Logging out

Click the red **X** button next to your CID to log out. This is only available when you're disconnected from vStrips — disconnect first if you need to log out.
