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

## Schemes of work (from 3.8.0)
The KS4 schemes arrive in one file, `Classbook-schemes.json`. Keep it in OneDrive. **Do not upload it to this public repository.**
- First time: ⚙ → Schemes of work → Choose the schemes file, and pick it from OneDrive.
- After an update: replace the file in OneDrive, then tap Check for scheme updates. Classbook lists what changed.
- Class progress, notes and accepted kit lists are kept. A kit list that no longer matches the scheme is flagged, not replaced.
- A copy of the file in the sync folder (e.g. Documents/Classbook) also works.

## Trips, closures and swapped lessons (from 3.10.0)
- Tap the date at the top of a day on the Week or Req tab (or "Cancel lesson…" in a lesson) and tick the lessons that won't run, or choose
  "The whole day", with a last day for longer closures. Later lessons move along. Classbook lists what moved and what to check, with Undo.
- Kit already on a sent requisition shows as AMENDED. Print requests and homework dates are pointed out, never changed for you.
- "Teach a different lesson" puts another lesson in this slot, or something that isn't in the scheme. The lesson you skip comes next.

## Changes for next time (from 3.10.0)
Tap "Change for next time" under a lesson in the scheme, or in End of lesson. The notes belong to the scheme's lesson, not the class, and stay
when the schemes file is updated. On the laptop desk, copy or save the list, then tick notes off once the lesson is changed. Don't name pupils.

## Adding features in a chat
Attach the current index.html to the chat — never a backup or Arbor file, as those hold pupil data.

## Updating from Phase 1
Save a backup first. Then replace index.html and sw.js on GitHub. Open the app at home on wifi: it
updates itself and converts your data automatically (data format v1 → v2).

## Daily routine (no wifi at school)
- Morning: tap ☀ (school day mode). Optional: ⌚ Send today's reminders to your phone (Quick Share).
  On the phone, save the file to "My calendar (phone)" so it stays off the cloud. Your Galaxy Watch buzzes from it.
- End of day: ⚙ → Save backup. Copy the .json to the laptop by USB, as a safe copy.

## Requisitions and printing on the laptop (from 3.9.0)
The tablet keeps the real data. The laptop works on a small copy held in memory, then sends back what changed.
1. Tablet: Req → Send to laptop. Share it by Bluetooth or Quick Share, or save it and use USB. The file has class
   codes, kit lists, schemes and class sizes, but no pupil names, marks or notes.
2. Laptop: ⚙ → Open laptop desk (or add #desk to the address) and choose the file.
3. Requisitions: record any lesson it asks about, accept or edit the suggestions, Print week, Mark as sent.
   A kit list over 8 lines prints on its own sheet, and the grid says "See attached sheet 1". Change the limit in ⚙,
   or choose for one lesson when you open it. The sheet's look is set by REQ_LAYOUT near "the printed requisition".
   Where a practical has versions (A, B or C), open the lesson and choose one: only that kit is ordered.
4. Printing: tick the lessons, Copy and open email, Ctrl+V, send it, then "I've sent it". Add classes with no scheme by hand.
5. Finish → Save return file. On the tablet: ⚙ → Bring in a file from the laptop.
The reprographics address is typed in Printing settings and stays on the device. Never put it in these files.

## Desk buddy Bluetooth protocol (v1)
Device name starts with "Classbook". Service 7a1c0001-5c1a-4b9e-9a3e-c1a55b00c001.
- RX 7a1c0002-…: tablet writes. Each write = 1 flag byte + up to 180 bytes of UTF-8 JSON.
  Flags: 0x01 first, 0x02 middle, 0x03 last, 0x04 only chunk.
- TX 7a1c0003-…: buddy notifies JSON: {"a":"done","i":"<id>"} or {"a":"snz","i":"<id>","t":<unix secs>}.
- Payload: {"v":1,"now":<unix secs>,"tz":<minutes east of UTC>,
  "day":[["09:25","10:15","11L2"],...],
  "rem":[{"i":"<id>","t":<unix secs>,"l":"11L2 · AB · Chase HW…","s":[["lesson with 11L2",<unix secs>],...]}]}
  Pupils appear as initials only. The tablet resends after every change and every 30 minutes.
