# Privacy policy — Nufi Server

**Last updated: 2026-12-25**

## The short version
Nufi Server turns your phone into a server on your own network. It has no cloud service, no account
with us, no analytics and no ads. We do not collect, receive or share any of your data. What the app
holds stays on your phone and is served only to devices that sign in to it.

## What Nufi Server stores on your device
- the web login (username and a salted hash of the password, never the password itself) you create during setup
- app settings, such as the port, which modules are on, and the folder you granted to each module
- a search index and a music index built from the folders you granted (file names, titles, artists, albums, cover art)
- a short log of server events (such as the server starting or stopping) shown on the dashboard

This is kept in the app's private storage. It is not uploaded anywhere.

## Your files
Nufi Server only reaches the folders you choose through the Android folder picker. It cannot read
anything else. Files are sent only to a browser or device that has signed in to your server, and only
for modules you have enabled. Deleting a module removes its settings and folder grant, never your files.

## Network use
The app runs a web server on your phone, reachable on your local network (and wherever you choose to
expose that network, for example through a VPN you set up yourself). It makes no connections to our
servers or to any third party. Sign-in sessions are kept in memory, repeated failed logins are rate
limited, and the server runs only while you start it.

## Permissions
- **Internet / network**: to run the local web server.
- **Foreground service**: to keep the server running with a visible notification while it is on.
- **Notifications**: to show that notification.
- **Wake lock**: to keep the phone serving while the screen is off.
- **Folder access**: granted by you, per folder, through the system picker.

## Device status
The dashboard and status page show the phone's battery level and similar device status, and your local
network address. This is read on the device and shown only to you and to signed-in users.

## What Nufi Server does not do
- No analytics, crash reporting or advertising identifiers.
- No ads or advertising SDKs.
- No location tracking, and no access to contacts, messages or call history.
- No selling or sharing of information, because we never receive any.

## Your responsibility
Anyone who has your login and can reach your server can see the files in the modules you enabled. Use
a strong password, and stop the server when you do not need it.

## Deleting your data
Clear the app's storage or uninstall it to remove all settings, the login and the indexes. Your own
files are never touched. There is no server-side copy for us to delete.

## Children
Nufi Server is not directed at children under 13.

## Changes to this policy
If a future version sends any data off your device, this policy will be updated first and the app will
ask for your consent.

## Contact
Questions about this policy: `abhiramvanand@gmail.com`
