# Naughty Dates — sample-day feedback

A touch kiosk for the people tasting Naughty Dates (a date, stuffed with peanut butter, covered in chocolate). Strangers answer on the iPhone or iPad you hand them. You learn whether the product is good, and what to change.

Everything lives in `index.html` (CSS and JavaScript inline). No build, no CDN. Once the page has loaded it works offline. Answers stay in this browser’s `localStorage` until you export or delete them. Nothing is sent to a server.

## Run it

Open `index.html` in Safari, or serve the folder:

```bash
python3 -m http.server 8741
```

Then visit `http://127.0.0.1:8741/`.

Add it to the iPhone or iPad Home Screen from Safari’s Share sheet (Add to Home Screen) so it opens full screen. Keep `manifest.webmanifest`, `icon.svg`, and the PNG icons beside `index.html`. Home Screen install works best from a hosted URL, not a `file://` tab.

Use a normal Safari tab or the Home Screen icon. If storage is blocked, including in Private Browsing, the page shows a small “Not saving” flag and a warning on the founders’ screen. Nothing is saved silently.

## Logo

The stall screen uses `logo.png` (the date mark and the “naughty date” wordmark, on a transparent background). The script lettering lives in the logo itself. The small header icon uses `icon-192.png`, which is just the date on the cream background, matching the Home Screen icons. Titles on the page use a bold system sans-serif. If `logo.png` is missing, the page draws the built-in date instead.

## On the day

Hand the device over. The survey is mostly taps and takes under a minute. An abandoned survey returns to the start after two minutes without a touch, or sooner if someone taps **Start over**. After submit, a thank-you screen resets itself in about five seconds for the next person.

After a thumbs up (or “Tell us more” from thumbs down), the survey asks whether they’d buy them, then the too-expensive and too-cheap prices for one piece in a café (`PIECE_PRICE_CHIPS` in `index.html`), then peanut butter, sweetness, date moisture, chewiness, size and flavour variations, then email. Every question page has a small **Skip to the end** link: it saves the answers so far straight away (CSV `skipped_at` = when; `completed` stays “no” unless they finish the email page) and jumps to the email page, so the row is kept even if they walk off. An email is stored only when the launch-consent box is ticked.

The opening screen is the first question: a thumbs up continues into the full survey, and a thumbs down asks what put them off. Either way it is saved.

## Founders’ screen

On the logo:

- long-press for 3 seconds, or
- tap it 5 times,

then enter PIN **2580**.

You get the response count, averages, a distribution for each choice, written comments, and any emails people asked you to keep. From there:

- **Export CSV** opens the iOS share sheet when the browser allows sharing a file, and downloads the file otherwise.
- **Copy JSON** copies every response.
- **Clear all data** asks you to confirm, then type DELETE, before anything is removed.

The PIN only stops a casual customer opening the summary. It is not encryption. Anyone with the unlocked device can read the saved answers, including emails. Export the CSV, then clear the device when the day is over. Emails are not sent automatically — if you promised a launch note, that list is in the CSV.

## Files

- `index.html` — the kiosk
- `logo.png` — the logo on the stall screen. Replace this file to change it.
- `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` — Home Screen icon and full-screen metadata
