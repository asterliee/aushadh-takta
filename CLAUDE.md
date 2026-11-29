# औषधांचा तक्ता (Aushadhancha Takta)

A Marathi-first web app that turns a family's medicine list into a large pictorial chart, to print and stick on a wall or to share as an image on WhatsApp.

## Who it is for

- **Fills it in:** a family member or caregiver, on an Android phone, who prefers Marathi and is not comfortable in English.
- **Reads the result:** an elderly person, possibly with weak eyesight or low reading confidence, often with no phone of their own.

## Why it is a chart maker and not a reminder app

Reminder apps already exist (Medisafe, MyTherapy, RemindMe), a few with Marathi. A static site cannot ring a reliable alarm when the browser is closed, and an alarm that sometimes fails is worse than none. So this project makes a printed or shared chart, which needs no notifications and reaches people who do not use a phone.

## Hard constraints

- Hosted on GitHub Pages: static files only, no server, no secret keys.
- All data stays on the device. Nothing is uploaded. The page says so to the user, so this must stay true.
- No medical advice. The app records what the doctor prescribed. It never suggests medicines, doses, or timings.
- Must work on low-end Android phones and slow connections. Keep the page small and avoid heavy libraries.

## Language rules

- All interface text is Marathi, in everyday spoken style. Avoid heavily Sanskritised or official vocabulary.
- `<html lang="mr">` must stay, so fonts use Marathi letterforms.
- Accept whatever numerals the user types; show dates with the `mr-IN` locale.
- Every new string should be checked by a native Marathi speaker before release. The current copy has **not** been reviewed by one.

## Current state

One file, `index.html`, with inline CSS and JavaScript and no build step. Open it in a browser to run it.

Screens:

- **Home** is the chart itself: four time bands (सकाळी, दुपारी, संध्याकाळी, रात्री), each with its own colour and icon. Tapping a medicine opens it for changes. A fixed bottom bar holds the two main actions, "औषध जोडा" and "छापा किंवा पाठवा".
- **Add or change a medicine** is a full-screen sheet that asks one thing at a time in three steps: which medicine and how it looks, when to take it, how much and with food or not.
- **Print or send** is a small bottom sheet with share, save image, and print.
- **Empty state** offers "पहिले औषध जोडा" and a sample chart.

Design choices borrowed from existing medicine apps:

- One question per screen with a progress bar, and a shape and colour picker for the pill (as in Apple's Health medication setup).
- The day split into morning, noon, evening, and night as the main view (as in Medisafe's pillbox).
- Flat tinted surfaces, few borders, one green action colour (as in MyTherapy).

What works (tested in headless Chromium only):

- Add, change, and delete medicines: name, photo or drawn picture with colour, times of day, dose, meal relation, note.
- Print stylesheet for A4, which adds outlines so bands read in black and white.
- Image export at 1080px wide, drawn by hand on a canvas (`buildCanvas`), no libraries.
- Share through the Web Share API where the browser supports sharing files.
- Read-aloud per time band ("ऐका") through `speechSynthesis`, preferring a Marathi voice and falling back to Hindi.
- Saves to `localStorage` under `aushadh-takta-v1`; falls back to memory if storage is unavailable.
- Light and dark theme on screen. Print and the exported image are always light.

Not yet tested: real Android phones, Safari and iOS, real printers, real Marathi voices.

## Code map (all inside `index.html`)

- `TIMES`, `MEALS`, `FORMS`, `COLORS`, `DOSES`: all option lists and their Marathi labels.
- `timeIcon`, `pillSvg`, `uiIcon`: SVG strings, used for the screen, print, and image export alike. Change a picture here and it changes everywhere.
- `cleanMed`: validates anything read from storage or the sheet. Colours and shapes must come from the fixed lists, because they are inserted into SVG markup.
- `openSheet`, `showStep`, `next`, `syncSheet`: the three-step add and change sheet (`<dialog id="sheet">`).
- `render`: the home screen chart, also used for print.
- `buildCanvas`: the exported image. It mirrors `render`; keep the two in step when the chart layout changes.
- `wireHome`: bottom bar, empty state, and the print or send sheet (`<dialog id="send">`).
- `confirmTap`: two-tap confirmation used instead of browser dialogs.

User text is always inserted with `textContent`. Keep it that way.

## Next steps, roughly in order

1. Test on two or three real low-end Android phones, and watch one caregiver use it without help.
2. Native-speaker review of all Marathi text.
3. Make it installable and offline: add `manifest.webmanifest`, icons, and a small service worker. Self-host the Mukta font files so the app does not depend on Google Fonts.
4. Move photos from `localStorage` to IndexedDB. Photos are stored as data URLs and the roughly 5 MB limit will be reached after a few dozen.
5. A different dose for each time of day (for example one tablet in the morning, half at night).
6. Days of the week, for medicines not taken daily. Today this goes in the free-text note.
7. Calendar export (`.ics`) with Marathi reminder text, so the phone's own calendar can ring.
8. More than one person's chart on the same phone.
9. A backup file to export and import, so a chart survives a phone change.
10. Split the single file into `index.html`, `style.css`, and `app.js` once it grows; still no build step unless there is a clear need.

## Deploying

Push to the repository's default branch, then in the repository settings enable Pages and deploy from that branch's root. The site appears at `https://<account>.github.io/<repository>/`.
