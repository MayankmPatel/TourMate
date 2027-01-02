# GroupYatra Privacy Policy

Last updated: 2 January 2027

GroupYatra lets a group share live locations during a tour. There are no accounts or ads.

## What the app uses

- **Your location**, while you are in a tour and sharing is on. This continues when the app is in the
  background or the screen is off, and a notification is shown the whole time. Your speed is sent with it.
- **SOS**: if you send one, the group gets your location even if you paused sharing, until you cancel it.
- **Your trip's distance and speeds**, kept only on your phone.
- **The destination** a tour creator sets, and where the creator was at that moment as the start of the
  group's route, shared with the group. If the creator takes another road, places passed on it are added.
- **Your name**, and **your mobile number** if you choose to enter it.
- **Friends' names and numbers** that a tour creator types in or picks from contacts. The app reads
  only the contact you pick.
- **The camera**, only to scan a Tour ID QR code. Pictures are not stored or sent.

## Who can see it

Your name, number and location are encrypted on your phone with a key made from the Tour ID, then sent
through a message server (currently HiveMQ's public server). **Anyone who has the Tour ID can read
them**, so share it only with people you trust.

These services receive technical data such as your IP address, and:

- **OpenStreetMap map tiles**: the map area you are viewing.
- **OpenStreetMap routing (routing.openstreetmap.de)**: your position and your friend's or the destination's position, sent
  over an encrypted connection only when you ask for a path, and again as you move while it is shown. When
  a tour has a destination, every member's phone also sends the group route's start, added places and
  destination.
- **OpenStreetMap search (nominatim.openstreetmap.org)**: the words you type when searching for a
  destination, and the app's language.
- **GitHub**: a request for the app's settings file.
- **The message server**: a random ID for your phone, which is not encrypted.
- **Google ML Kit**, which reads QR codes: phone model and Android version, app version, an ID for this
  installation, and performance and error data, used by Google for diagnostics and usage analytics.

We do not sell your data.

## How long it is kept

The message server is told to delete tour data when the tour ends. Leaving a tour deletes your last
location from it. Your name, number, tour list and trip distances stay on your phone until you clear the app's data or
uninstall it.

## Your choices

Turn off "Share my location" in Settings, leave the tour, or remove the location permission at any time.

## Contact

Questions or deletion requests: https://github.com/MayankmPatel/TourMate/issues
(this page is public, so do not post personal details there).
