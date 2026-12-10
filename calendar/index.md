# Calendar – Privacy Policy

*Last updated: 10 December 2026*

Calendar (`uk.philbrown.calendar`) is a calendar viewer and editor for Android phones, with a
companion app for Wear OS watches. It is published by philbrown.uk.

## Summary

Calendar does not share or sell any personal data, and the developer receives none. It has no
accounts, no analytics and no advertising. The only data it sends off your phone is for event
locations: what you type in an event's location goes to Google Maps for place suggestions and
map previews, and Android's built-in address lookup may also send it to Google. Both are
described below, and the Google Maps features can be turned off in Settings.

## Calendar data

The phone app reads and writes events through Android's built-in calendar storage (the
Calendar Provider), using the calendar permissions you grant. Those events belong to the
calendar accounts already on your phone, such as Google Calendar. Any syncing of those
accounts is done by Android and the account provider, not by this app.

## Event locations

When you open an event that has a location, the app may ask Android's built-in address lookup
(the Geocoder) to turn the location text, such as "5 High Street", into a full address. It does
the same once for the home area you enter in Settings, if you set one. On most phones the lookup
is provided by Google Play services, which sends the text to Google to find the address, under
Google's own privacy policy. The app only passes the text to Android and does not send it
anywhere itself. Results are kept in memory until the app closes. The home area's name and map
position are stored on your device with your other settings.

## Google Maps place suggestions and map previews

While you type in an event's Location field, the app sends the text to the Google Maps Places
API to suggest matching places, together with your phone's language and region, and a point to
rank results near. That point is your phone's approximate position if you allow the app to use
your location, or otherwise the home area from Settings. When you pick a suggestion, the app asks
Google for that place's address and map position. When you open an event whose location has been
matched to a place, the app fetches a map image of that position from the Google Maps Static
API. Google receives these requests, along with your phone's IP address, under the
[Google Privacy Policy](https://policies.google.com/privacy). The app keeps suggestions in memory
only, until it closes. Map images are also kept in the app's cache on your phone for as long as
Google allows (currently a day), so reopening an event doesn't fetch its map again.

You can turn these features off under Settings > Google Maps. Nothing is then sent to Google
Maps by the app.

Tapping Map, Directions or a link in the location opens it in another app, such as your map app
or browser, which then handles it under its own privacy policy.

## Sharing and importing events

When you share an event, as text or as a calendar (.ics) file, it goes only to the app you pick,
which then handles it under its own privacy policy. The .ics file is written to the app's cache
on your phone just for that share. When another app asks Calendar to add an event, or you open
an .ics file with it, the app reads it on your phone and shows it in the edit screen. Nothing is
saved until you tap Save.

## Watch companion

If you install the Wear OS app, the phone app sends a summary of upcoming events to your own
paired watch: calendar names and colours, and event titles, times, locations and shortened
descriptions. It uses the Wearable Data Layer in Google Play services. That is usually a
direct Bluetooth connection, but when the devices aren't directly connected Google Play
services may relay the data over an encrypted connection. The data is only delivered to watches
paired with your phone and signed into your account. It is never sent to the developer or
anyone else. In the other direction, the watch app tells the phone its version number and
the watch's device name, which the phone shows under Settings > About. When you tap "Open on
phone" on the watch, it asks the phone, through Google's Wear OS services, to open that event,
identified by its event number and start time.

## Settings

Your display preferences, such as which calendars are shown, the terms you've hidden and your
home area, are
stored on your device. If Android's backup is turned on, Android may include them in the
backup to your Google account, as it does for other apps.

## Permissions

- **Calendar (read and write):** to show your events and let you create, edit and delete them.
- **Internet:** for the Google Maps place suggestions and map previews described above.
- **Approximate location (optional):** asked for once, the first time you edit a location, to
  rank place suggestions near where you are. It is only read while you are typing a location in
  the app, never in the background, and it is not stored. Suggestions still work without it.
- **Network state, wake lock, run at startup, foreground service:** these come from Google Play
  services and Android's background-work library. They keep the watch summary up to date.

## Children

The app is not directed at children.

## Changes

Any changes to this policy will be posted at this address with a new date.

## Contact

philbr58@gmail.com
