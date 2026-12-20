# Classbook — Phase 2

Zero-dependency teaching app: timetable, seating plans, pupil panel, AtL, homework, reminders, mark book,
end-of-lesson sheet, Arbor import, backups, laptop desk view, phone/watch reminders and a Bluetooth desk buddy link.
All pupil data stays in the tablet's browser storage (IndexedDB). These files contain **no pupil data**.

## Files
- index.html — the whole app
- sw.js — makes it work offline
- manifest.webmanifest, icon-192.png, icon-512.png — let Android install it

## Put it online (once, about 10 minutes)
1. Create a free GitHub account, then a new **public** repository named `classbook`.
2. Upload these five files (Add file → Upload files → Commit).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)` → Save.
4. After a minute your app is at `https://YOUR-NAME.github.io/classbook/`.

## Install on the Galaxy Tab
1. Open that address in Chrome.
2. Menu ⋮ → "Add to home screen" → Install.
3. Open it from the home-screen icon. In ⚙: Protect storage, allow notifications, set the lock.
4. ⚙ → Arbor import → choose the export.

## Updating without losing data
Your data lives in the tablet, not in these files. To update: upload the new index.html (and sw.js) to the
same repository, replacing the old ones. Next time you open the app it picks up the new version; your data stays.
Each backup records its data-format version, and newer app versions convert older data automatically.
Always save a backup before an update, just in case.

## Adding features in a chat
Attach the current index.html to the chat — never a backup or Arbor file, as those hold pupil data.

## Updating from Phase 1
Save a backup first. Then replace index.html and sw.js on GitHub. Open the app at home on wifi: it
updates itself and converts your data automatically (data format v1 → v2).

## Daily routine (no wifi at school)
- Morning: tap ☀ (school day mode). Optional: ⌚ Send today's reminders to your phone (Quick Share).
  On the phone, save the file to "My calendar (phone)" so it stays off the cloud. Your Galaxy Watch buzzes from it.
- End of day: ⚙ → Save backup. Copy the .json to the laptop by USB.
- Laptop: open Classbook → ⚙ → Open laptop desk view (or add #desk to the address). Open the file, copy
  homework into Teams web, tick Posted, Save return file. Nothing is kept on the laptop.
- Copy the return file and the latest Arbor export to the tablet. ⚙ → Bring in a file from the laptop.

## Desk buddy Bluetooth protocol (v1)
Device name starts with "Classbook". Service 7a1c0001-5c1a-4b9e-9a3e-c1a55b00c001.
- RX 7a1c0002-…: tablet writes. Each write = 1 flag byte + up to 180 bytes of UTF-8 JSON.
  Flags: 0x01 first, 0x02 middle, 0x03 last, 0x04 only chunk.
- TX 7a1c0003-…: buddy notifies JSON: {"a":"done","i":"<id>"} or {"a":"snz","i":"<id>","t":<unix secs>}.
- Payload: {"v":1,"now":<unix secs>,"tz":<minutes east of UTC>,
  "day":[["09:25","10:15","11L2"],...],
  "rem":[{"i":"<id>","t":<unix secs>,"l":"11L2 · AB · Chase HW…","s":[["lesson with 11L2",<unix secs>],...]}]}
  Pupils appear as initials only. The tablet resends after every change and every 30 minutes.
