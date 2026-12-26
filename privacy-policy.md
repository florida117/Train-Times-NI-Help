# Privacy Policy — Train Times NI

**Version 3.0 · 26 December 2026**

Applies to the Train Times NI apps for iOS, iPadOS, watchOS and Android. The app was called
Station Stats NI before version 2026.8.

Train Times NI is an independent, unofficial app developed by Kurtis Bell. It is not
produced or published by Translink or NI Railways, and is not endorsed by or affiliated
with them.

## The short version

There are no accounts, no sign-in, no analytics, no advertising and no tracking. The app
never asks for your name, email address or location.

**On Android and Apple Watch, the app sends nothing to the developer.**

**On iPhone and iPad, from version 2026.9, two optional features use a server run by the
developer:** following a train on the Lock Screen, and usual trains. If you use them, the
server is told which trains to watch. It isn't told who you are. If you never use them, or
have an earlier version, nothing is sent to it.

## What the app stores on your device

Your favourite stations, your preferred station order for each line, your usual trains and
your app settings are stored on your device.

- **iPhone, iPad and Apple Watch:** favourites also sync between your own devices through
  your iCloud account. The developer can't see them.
- **Android:** if backup is turned on for your device, Android may include the app's data in
  the backup in your Google account. The developer can't see it.

Uninstalling the app removes its data from the device. Copies in your iCloud account or your
device backups are managed in your Apple or Google settings.

## Following a train (iPhone and iPad)

When you follow a train, the app sends the developer's server:

- the station you are following it from;
- the train: its time, destination, line, platform and service details;
- the stop you get off at, if you choose one;
- a random ID, made new each time you follow a train, so the app can say when you stop;
- a token from Apple that lets the server update that one train on your Lock Screen, and do
  nothing else;
- if you allow notifications, a second token from Apple that lets the server send this app's
  notifications to your device;
- whether the app is a released or a test version.

The server uses this to look up the train, send updates to your Lock Screen, and notify you
when the train is arriving or about to leave, changes platform or is cancelled, or is nearly at
your stop. It sends no other notifications, and receives nothing else that identifies your
device.

The record, tokens included, is deleted when you stop following, or once the train has left,
normally within an hour. If you chose a stop, it is kept until the train gets there. If you
swipe the train away while your device is locked, the server may not hear about it until its
next update fails, you next open the app or the train leaves.

## Usual trains (iPhone and iPad)

A usual train appears on your Lock Screen by itself shortly before it leaves, so the server
has to keep your list. If you save any, the app sends:

- each usual train's station, time, destination and days, and the stop you get off at if you
  choose one;
- a random ID for your list;
- a token from Apple that lets the server start this app's Live Activities on your device,
  and do nothing else;
- whether the app is a released or a test version.

The server also notes the last day it dealt with each train, so that none starts twice.

There is no name or account attached, but a list like this can describe someone's regular
journey, so it is treated as personal data. It is used only to start your trains.

When one starts, it becomes a train you are following, and the section above applies to it.

- **Remove a train** in the app and it is removed from the server.
- **Remove your last one** and everything above is deleted from the server.
- **Delete the app** and the server deletes your list when Apple reports that the token no
  longer works, or after 60 days at most.
- **Stop opening the app** and your list is deleted 60 days after the app last sent it.

The server's copy of these lists isn't included in backups, so nothing deleted is kept there.

Removing a train needs an internet connection. If you are offline, the app tells the server
the next time you open it with a connection.

## How the server handles requests

- **IP addresses.** The server sees the IP address a request comes from and uses it to limit
  how many requests one address can make and how many trains it can have followed. It is held
  in memory only, until those trains have gone, and is never saved to disk or written to a log.
- **Logs.** The server's log says things like "A phone followed the 08:12 Bangor → Grand
  Central". It doesn't record IP addresses, tokens or the random IDs.

Two companies handle this data so the features can work:

- **Cloudflare** carries requests between the app and the server, and sees your IP address
  as it does so.
- **Apple** delivers the updates and notifications to your device through its push
  notification service.

Both may handle data outside the UK, under their own privacy policies. Nothing is sold, or
shared with anyone else.

## Live travel and weather information

All versions of the app request live information from:

- **Translink Open Data** (`opendata.translinkniplanner.co.uk`): departures, journey
  planning and line status.
- **Translink's website** (`translink.co.uk`): service incidents.
- **The Met Office** (`metoffice.gov.uk`): severe weather warnings for Northern Ireland.

These requests contain only what is needed to answer them, such as the station or journey
you are looking at. They carry no name, account, device identifier or advertising ID. The
Translink API key belongs to the developer and doesn't identify you.

As with any internet request, these services see your device's IP address. How they handle
it is covered by their own privacy policies. When the developer's server looks up a train
for you, Translink sees the server's address, not yours.

## What the app does not do

- It does not access your location.
- It does not access your contacts, photos, camera, microphone, calendar or files.
- It does not contain analytics, crash-reporting or advertising software.

The Android app asks for two permissions, both granted automatically and neither giving access
to personal data: `INTERNET`, to fetch departures, and `ACCESS_NETWORK_STATE`, to tell when
you're offline.

## Your rights

Kurtis Bell is responsible for the personal data described here. The legal basis for using
it is legitimate interests: providing a feature you chose to use, and protecting the server
from misuse.

Under UK data protection law you can ask for a copy of your data, ask for it to be corrected
or deleted, or object to its use. The quickest way to delete it is to remove your usual
trains in the app. The server doesn't know whose list is whose, so the developer may not be
able to find yours from a name or email address.

If you are unhappy with how your data is handled, you can complain to the
[Information Commissioner's Office](https://ico.org.uk/make-a-complaint/).

## Children

The app is not directed at children. It never asks anyone's age or name.

## Changes to this policy

Changes are published here with a new version number and date. From version 2026.8, the
link in the app always opens the latest version.

## Contact

If you email the developer, your address and message are used only to reply to you.

- iPhone, iPad and Apple Watch: appledev@kurtisbell.me
- Android: androiddev@kurtisbell.me
