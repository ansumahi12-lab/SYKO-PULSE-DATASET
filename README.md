# SYKO Pulse — Niche Performance Audit Dataset

Faceless-documentary YouTube niches, ranked by real 12-month performance.
Videos published 9 Dec 2025 – 9 Dec 2026. **13 niches, 323 channels, 37,492 videos.**

Website: https://ansumahi12-lab.github.io/SYKO-PULSE-DATASET/

## Niche ranking (median views / day, established channels)

| # | Niche | Median views/day | Established channels | Confidence |
|---|-------|------------------|----------------------|------------|
| 1 | Crime / True Crime | 1,581.6 | 22 | High |
| 2 | Technology / AI | 1,177.0 | — | Low (generalists inflated) |
| 3 | Mysteries / Paranormal | 1,061.2 | 4 | Thin evidence, high upside |
| 4 | Disasters / Aviation | 693.3 | 15 | High |
| 5 | CIA / Intelligence / Espionage | 670.9 | 4 | Low (thin dedicated evidence) |
| 6 | Politics / Geopolitics | 637.8 | 17 | High |
| 7 | Business / Finance | 620.5 | 17 | High |
| 8 | Geography / Culture | 486.6 | 17 | High |
| 9 | History / Wars / Empires | 343.0 | 18 | High |
| 10 | Education / Biography | 272.0 | 9 | Medium |
| 11 | Science / Space / Nature / Wildlife | 183.4 | 19 | High |
| 12 | Gaming / Internet Culture | 72.5 | 9 | High |
| 13 | Health / Psychology | 55.9 | 3 | Weakest faceless niche |

Method: median of channel-median views/day among established channels (10,000+ subscribers,
10+ videos in window). Views/day = current views / days since publication. Shorts = duration ≤ 61s.
Hindi-language channels dominate top videos in History, Politics, Business and Disasters.

## Files

- `channels.csv` — 323 channels, 14 columns:
  `niche,niche_id,channel_id,channel_title,subs,video_count_12m,median_views,median_views_per_day,median_views_per_sub,shorts_count,longform_count,median_shorts_views,median_longform_views,qualifies_reason`
- `videos.csv` — 37,492 videos, 13 columns (6.6 MB):
  `niche,niche_id,channel_id,channel_title,video_id,title,published_at,duration_sec,is_shorts,view_count,like_count,comment_count,views_per_day`
- `videos-part01.csv` … `videos-part08.csv` — the same 37,492 videos split into 8 parts,
  each under 1 MB, each with the header row.
- `videos-page01.html` … `videos-page75.html` — all videos as browsable pages, 500 per page.
- `top-video.json` — each channel's top video by views/day (video_id, title, duration).
- `top3-style-analysis.md` — frame-by-frame editing-style analysis of the top videos from
  the top 3 faceless channels (Professor Of How, Hidden Ops India, World Ji Ke),
  with timestamps, cut pace, captions, visuals, narration and what to copy.
- `index.html` — the website (ranking, download links, searchable tables).

## Editing-style references (FACELESS ONLY)

Style references cover faceless channels only. 32 presenter/anchor-led channels are
excluded from style references (The Daily Show, CNN, Veritasium, Cleo Abram, IGN,
BBC News, etc.). 286 faceless channels have a 15-second style-clip link on the website:
each plays its channel's top video's first 15 seconds (the hook) via YouTube embed.

Note: Professor Of How is kept with a note — its host appears on camera in about 1 of 3
shots, so it is not fully faceless; its 3D-reenactment layer is the copyable part.

## Source

YouTube Data API v3 audit, 9 Dec 2026. No credentials are stored in this repo.
