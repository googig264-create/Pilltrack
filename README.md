# PillTrack 6.7 — Swift Edition

[Open PillTrack](https://googig264-create.github.io/Pilltrack/)

Free personal medication tracker with timeline, calendar, analytics, stock history, journal and backup/restore.

## Privacy
New browser storage starts with empty medicine and journal arrays. Existing records remain local. The Share application link button shares only the public URL. Records are not encrypted or synchronized. Never upload private backups to GitHub.

## 6.3 changes
New shield/capsule icons, versioned icon URLs, public-link sharing, removal of K-Stone from the generic suggestion catalog.

## Install
Upload all six files to the repository root. Existing installed shortcuts may retain old icons; back up before changing installation. Background reminders are not guaranteed.

## 6.7 changes
Four color-coded SVG time-of-day icons in dose cards and timeline, with light/dark gradients. Existing storage and inventory logic retained.

## Flow update
Timeline groups by time of day, filters by recorded status, and opens the exact dose card.

### Swift update
Today timeline includes a progress summary, next unrecorded dose, and a direct Taken action using the existing dose controls.
