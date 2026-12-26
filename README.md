# TESS FPS 진단 리포트 — free diagnosis (KR / EN)

**Live: https://pixelrush-ai.github.io/tess-fps-optimizer/**

A single-file, offline **bottleneck diagnosis report** for competitive shooters. Pick a game, CPU,
GPU, memory, resolution (FHD / QHD) and refresh rate; press **[내 사양 진단하기]** and it reports
which side binds, one estimated average FPS range, the 1% low, frame time, the recommended cap and
the 3 in-game rows that move most on that exact build.

- 8 games (PUBG · VALORANT · War Dogs · CS2 · Apex Legends · Overwatch 2 · Call of Duty: Modern Warfare 4 · Delta Force)
- 25 CPUs (AMD AM4/AM5 + Intel 12th–14th, Core Ultra) and 31 GPUs (GeForce GTX 16/RTX 20–50, Radeon RX 6000/7000/9000)
- Memory 16/32/64 GB · refresh 144/240/360 Hz · resolution FHD 1920×1080 / QHD 2560×1440 · 3 symptoms
- Optional **current average FPS** field → compares your number with the estimated range
- KR / EN in one page, responsive down to phone width
- Nothing is pre-computed on load: the report opens only after you pick your build and press the button
- Everything is computed in the browser. No account, no upload, no tracking

## Free in this repository

| | Free (this page) | PRO report (single HTML file) |
| --- | --- | --- |
| Bottleneck · estimated FPS range · 1% low · cap | ✅ | ✅ |
| In-game rows | 3 (values + reasons) | all |
| Locked rows — **item names** | ✅ all {n} rows visible | ✅ |
| Locked rows — **values + reasons** | 🔒 locked | ✅ |
| Driver + Windows rows | item names only | ✅ values + reasons |
| Safe `.bat` — **full source code + SHA-256** | ✅ read / copy before buying | ✅ |
| `.bat` download | — (included in the PRO file) | ✅ |
| License | — | 1 key per purchase, works offline |

## The safe `.bat` — full code is public before purchase

The exact `.bat` text for your selection is shown in the page with its **SHA-256 hash** (the
downloaded file in the PRO build is byte-identical, UTF-8 / CRLF). It only changes:

restore point → registry backup → power plan → Game Mode / background apps → GameDVR, MPO →
telemetry policy → (HAGS on RTX 40/50) → Nagle → DNS. Menu: **1 apply / 2 restore / 3 exit**.

It never opens, reads or touches game files or anti-cheat (Vanguard · BattlEye · VAC · EAC ·
Ricochet · ACE), kernel drivers, Defender, services, `bcdedit`, or timer-resolution hacks.

## Numbers, stated plainly

FPS ranges are **model estimates** (±15%, ±20% for titles with thin public data), not measurements.
The page says so next to the number and shows a single range only. Real numbers move with map,
patch, driver and scene complexity. No frame-gain number is promised.

## TESS test PC (verified specs)

AMD Ryzen 5 5600X · ASUS ROG STRIX B550-A GAMING · 32 GB · NVIDIA RTX 3070 8 GB · 240 Hz ·
Windows 11 Pro (build 26200). Before/after measured numbers from this PC are not published yet and
are never invented — the page says so where they will go.

## PRO report

Bottleneck diagnosis report + every remaining settings row (in-game, driver, Windows) with values
and reasons + the `.bat` download as a bonus.

- Ko-fi $9.99 (card / PayPal, instant): https://ko-fi.com/s/d8d78fecea
- Kmong ₩9,900 (KR): listing is being prepared — no KR checkout button on the page yet
- Digital file (single HTML): no refunds after purchase — check the free diagnosis and the full
  `.bat` code first
- License: one buyer, personal use (no resale / redistribution / sharing)

## Run it locally

Download `index.html` from this repository and open it in Chrome or Edge. No server, no build step,
no network calls other than the optional web font.

## Contact

YouTube: https://www.youtube.com/@TessFPS · Ko-fi: https://ko-fi.com/tessfps · or open an issue here.
