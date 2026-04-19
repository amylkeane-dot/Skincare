# Skincare

A small mobile-first web app for tracking a weekly skincare routine — morning and evening steps for each day of the week, with swipe navigation, progress rings, and persistent check-off state.

## Features

- **Seven-day routine** — morning and evening lists for Mon–Sun
- **Tap to check off** each step; state saved in `localStorage`
- **Swipe left/right** to change days, with a rubberband bounce at the week boundary
- **Week strip** to jump to any day; progress bar under each day
- **Morning/Evening toggle** (segmented control)
- **Product badges** — `pre-shower`, `recovery`, `treatment`, `hair`
- **Future days** are disabled until the day arrives
- **Keyboard nav on desktop** — ←/→ change day, ↑/↓ switch section

## Run it

It's a single HTML file. Just open `index.html` in any modern browser, or serve the folder:

```sh
python -m http.server 8000
# visit http://localhost:8000
```

No build step, no dependencies (fonts load from Google Fonts CDN).

## Stack

Vanilla HTML/CSS/JS. Designed mobile-first, capped at 430px on desktop. Uses system fonts + Geist from Google Fonts.
