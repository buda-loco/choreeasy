# ChoreEasy 🏡

A tiny, phone-friendly chore tracker for housesitting at 22 Roberts Crescent
(6 July – 11 August 2026).

It's a single HTML file — no build step, no server, no accounts. Progress is
saved in the browser via `localStorage`.

## What's in it

- **Today** — a daily checklist (cat food & meds, goats, eggs, mail…) that
  resets each morning, plus a progress bar. On bin nights the "put the bins
  out" task appears automatically with the right colours.
- **Missed earlier** — anything left unticked on previous days surfaces at the
  top of the Today tab (missed medication gets a ⚠️). Tap a missed task to
  mark it done retroactively; the card disappears when you're caught up.
- **Every so often** — recurring tasks (kitty litter every ~3 days, chicken
  feeder weekly, indoor plants) tracked by when you last did them, with a
  "due" badge when it's time.
- **Bins** — the full Tuesday bin-night schedule with colour-coded bins and
  the next collection highlighted.
- **Notes** — the owners' full instructions, organised by topic (safety, cat,
  goats, chickens, plants, washing machine, cleaning, kitchen, power outage).
- **Contacts** — tap-to-call owner, friend and neighbour numbers, plus the
  Wi-Fi details, and a countdown until the owners return.

## Using it

Open `index.html` in any browser. On a phone, use "Add to Home Screen" to get
an app-like experience.

To share it between two phones easily, enable GitHub Pages on this repo
(Settings → Pages → deploy from the `main` branch) and open the URL on each
phone. Note that checklist progress is per-device.

> ⚠️ This app contains personal phone numbers and the house Wi-Fi password —
> keep the repository **private**.

The app opens with a 4-digit PIN screen (asked once per device) so a hosted
copy isn't casually browsable. It's a deterrent, not encryption — the data is
still in the page source. To change the PIN, open the browser console, run
`djb2("<new pin>")`, and replace the `PIN_HASH` value in `index.html`.
