# Wayfare – Privacy Policy

*Last updated: 11 December 2026*

Wayfare (`uk.philbrown.wayfare`) is a travel and food journal for Android phones. It records
trips day by day, with notes, meals, drinks, places and photos. It is published by
philbrown.uk.

## Summary

Wayfare does not collect, share or sell any data. It has no accounts, no analytics and no
advertising. Everything you record stays on your phone unless you choose to save a copy
somewhere else. The only things that go over the internet are the text you type into a place
field, to suggest matching places, and the map of a trip when you open it (see Place
suggestions and the trip map below). You can turn both off.

## Your journal

Your trips, day details and entries are stored in the app's private storage on your phone.
Entries include their text, ratings, prices, times and photos. A day's details and entries can
include the map position of their town or venue, when it was picked from place suggestions. Photos you add are copied into
that storage, reduced in size, so the journal doesn't depend on your gallery. Android's own
backup is turned off for Wayfare, so the journal is not copied to your Google account by
Android.

## Photos

- **Camera** uses your phone's camera app, and **Gallery** uses Android's photo picker. Wayfare
  only receives the photos you take or pick, and needs no permission for them.
- **From <date>** lists the photos in your library that were taken on an entry's date, so you
  can choose some to add. This uses the photo permission described below. Wayfare reads only
  each photo's date and shows the pictures on your screen. Nothing about your library is stored
  or sent anywhere, and only the photos you tick are copied into the journal. On Android 14
  and later you can let Wayfare see only the photos you select.

## Place suggestions and the trip map

While you type a restaurant, bar, place, town or hotel name into an entry or a day's details,
Wayfare sends the text you have typed to the Google Maps Places API to suggest matching places,
together with your phone's language and region. When you pick a suggestion, Wayfare tells
Google which one you picked, and puts its name in the field. When you pick the town or place
for a day, Wayfare also asks Google for its map position and stores it with that day, so that
suggestions for the day's restaurants and hotels can be ranked near it; that position is then
sent with those suggestion requests. When you pick a restaurant, bar or place for an entry,
Wayfare likewise asks for its map position and stores it with the entry, to show it on the
trip map. If you tap Find them under a trip's map, Wayfare sends the names of that trip's
restaurants, bars and places that have no map position yet to Google, each with its day's map
position, to look them up; it stores only the positions you tick. Google receives these requests,
along with your phone's IP address, under the
[Google Privacy Policy](https://policies.google.com/privacy). Nothing else from your journal is
sent: not the rest of the entry, its date or photos, and never your phone's own location. Suggestions are kept in
memory only while you type.

When you open a trip's map, the map is drawn by Google Maps, part of Google Play services on
your phone, which downloads the map for the area on screen from Google. The trip's places are
marked on it on your phone. Google Maps' use of data is covered by the Google Privacy Policy.

You can turn place suggestions and the map off in the Home menu (Place suggestions and map).
Wayfare then sends nothing over the internet.

## Exports, backups and printing

- **Export and import:** Wayfare writes a `.wayfare` file containing the chosen part of your
  journal, with its photos, only to a place you pick, such as a folder on your phone or Google
  Drive. It reads such a file only when you choose to import or open it. Once a file is saved
  in another app or service, that app or service looks after it under its own terms.
- **Automatic backups** are written to a folder on your phone that you choose. Wayfare keeps
  the newest five there and deletes older Wayfare backups in that folder. It never touches
  other files.
- **Restore** replaces your journal with a backup you choose. A copy of the journal you had
  before is kept in the app's private storage so the restore can be undone.
- **Print or save as PDF** uses Android's printing system. If you choose a network or cloud
  printer, that printing service receives the document in order to print it.

## Settings

Your preferences, such as the first day of the week, the backup folder and schedule, and
whether place suggestions and the map are on, are stored on your phone.

## Permissions

- **Internet:** only for place suggestions and the trip map, described above.
- **Photos and videos (read):** for From <date>, to find the photos taken on a given day. On
  Android 12 and earlier this is the storage permission.
- **Network state, wake lock, run at startup, foreground service:** these come from Android's
  background-work library, which runs the automatic backups and keeps them scheduled after a
  restart. Backups never use the internet; the library uses network state only as a possible
  condition for running work, and Wayfare doesn't set one.

## Children

The app is not directed at children.

## Changes

Any changes to this policy will be posted at this address with a new date.

## Contact

philbr58@gmail.com
