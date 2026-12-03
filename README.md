# PSRC — Peach State Running Club

The club website: social links, club history, leaders, and a photo dump from past events.

## Edit the content
Open `index.html`:
- **Social links & leaders** — update `leadersYear` and the `leaders` list each season (headshots live in `photos/leaders/`). the `CONFIG` block near the bottom (Instagram, TikTok, Strava, leader names/roles/bios).
- **Merch & payment** — `merch` and `payment` in the same `CONFIG` block (items, prices, sizes, Venmo/Cash App/Zelle, order form link).
- **History** — the `HISTORY` section (story paragraphs and timeline years).

## Add photos
Upload images into the `photos` folder, one sub-folder per event, e.g.

```
photos/
  2026-peachtree-road-race/
    group.jpg
    finish.jpg
  2026-holiday-fun-run/
    start.jpg
  leaders/          <- leader headshots (not shown in the gallery)
  merch/            <- product photos (not shown in the gallery)
```

On github.com: open `photos` → **Add file → Upload files** → drag photos in (type the event folder name in front of the file path). They appear on the site automatically, grouped by event.

## Put it online
Repo **Settings → Pages → Deploy from branch → `main` / root**. The site will be at `https://kev0p.github.io/peach-state-running-club/`.
