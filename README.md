# STILLFORM FOLD 08 · 折叠门之家 · 52.5 s
A 52.5-second architectural ad for **STILLFORM FOLD 08**, a six-panel folding glass door in deep bronze anodised aluminium. The product is invented; the house and the door come from one reference photo. A couple arrives at a concrete house in the hills at dusk, the door folds away, and the room becomes the terrace. Chinese copy is burned in; the brand and the product name stay Latin.

**▶ Watch online: https://quant202602.github.io/stillform-fold-08-52s/**

## How it works
| Piece | Role |
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame — the last frame, with the wordmark |
| [Release asset `stillform_fold_08_52s.mp4`](https://github.com/quant202602/stillform-fold-08-52s/releases/latest/download/stillform_fold_08_52s.mp4) | 960×544 H.264/AAC master (52.54 s, 24 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** (2 GiB per-file limit) instead of inside the repository (100 MiB per-file limit), so the repo stays tiny while GitHub's CDN serves the stream. The page uses `preload="metadata"` and the file is encoded with `+faststart`, so playback starts quickly and seeking works.

## Spec
| Picture | 960×544 (16:9), H.264 crf 15, 24 fps, 1261 frames, 52.542 s |
| Sound | AAC 192 kbit/s, 48 kHz stereo, I −16.04 LUFS, TP −2.22 dBTP |
| Copy | Chinese, burned in; STILLFORM and FOLD 08 stay Latin |
| This repo | the Chinese cut, `ad_v9_1261f_ann_zh.mp4` |

## The copy
| Time | English | Chinese |
|---|---|---|
| 0.58–2.33 | ROOM TO OPEN | 为开放而生 |
| 2.33–4.96 | STILLFORM PRESENTS | STILLFORM 出品 |
| 5.08–7.50 | THE ALL NEW FOLD 08 FOLDING DOOR | 全新 FOLD 08 折叠玻璃门 |
| 8.08–9.96 | PANELS FOLD FLAT | 面板折叠齐平 |
| 10.83–12.63 | FLUSH TRACK, NO STEP | 轨道齐平，无台阶 |
| 12.92–15.00 | ALL FOUR PANELS, ONE HAND | 四扇，单手全开 |
| 16.33–18.54 | RAIN OUTSIDE / DRY INSIDE | 室外下雨 / 室内干爽 |
| 22.00–24.50 | HIDDEN HINGE | 隐藏式铰链 |
| 25.00–33.33 | AUTOMATIC LOCK | 自动锁闭 |
| 36.88–38.71 | LIVE WIDER | 更宽的生活 |
| 39.21–40.67 | SUPERIOR COLD WEATHER PROTECTION | 卓越防寒 |
| 40.67–42.17 | TOP-RATED HEAT DEFENSE | 顶级隔热防护 |
| 46.21–48.21 | THE FUTURE WE PROTECT | 我们守护的未来 |
| 48.21–52.54 | STILLFORM FOLD 08 (wordmark) | STILLFORM FOLD 08 |

Every scene line is 20 px caps at 0.845 of the frame height, one line, no URL; HIDDEN HINGE sits at 0.780. Latin is tracked 0.18 em, Chinese 0.10 em. The two rain labels are not captions: they are part of the picture and fade in for 2 s in the rain shot.

## Structure
| Time | Section | Frames |
|---|---|---|
| 0–2.3 | aerial road in dry hills, rain, one car coming | 56 |
| 2.3–3.3 | the car stops; the two get out | 24 |
| 3.3–7.5 | the walk to the open door | 100 |
| 7.5–10.8 | the door alone: six panels in two folds | 78 |
| 10.8–13.8 | three macros: stile, frame edge, glass edge | 72 |
| 13.8–15.0 | her hand on the reclined pull | 30 |
| 15.0–16.0 | the room beyond the opening | 24 |
| 16.0–18.8 | rain on the closed glass, the two labels | 66 |
| 18.8–21.8 | dusk: the house, the opening, the pool | 72 |
| 21.8–24.8 | the hinge | 72 |
| 24.8–36.9 | the lock: hand, her profile, the glass, the bolt seats | 291 |
| 36.9–39.2 | the terrace and the pool at dusk | 56 |
| 39.2–40.7 | the ridge in cold weather | 36 |
| 40.7–42.2 | the sun in heat haze | 36 |
| 42.2–46.2 | close two-shot at the open door, no caption | 96 |
| 46.2–52.5 | the open folding door, the pair seen from behind, the house at dusk | 152 |

## Production
* **One house, one door.** The canon is a single photo of the house and the folding door; every plate is graded and composed against it. Same six panels, same deep bronze frame, same slim pull, in every shot.
* **Stills.** FLUX.2 klein 4B in ComfyUI on a GTX 1080 (8 GB), 20 steps, about 11 minutes a plate. The ending plate started from the film's own 0:20 dusk frame as a guide, so the house, pool and hills match the film.
* **Motion.** LTX 2B 0.9.8 for the inserts (glass, hardware, empty rooms — no faces). MiniMax H3 for the takes with people. The ending is a 107-frame H3 take off that plate, retimed 1.42× with `minterpolate` to 152 frames; the two only turn their heads, so the retime does not read as slow motion.
* **Captions.** Drawn once as transparent PNGs with Pillow — Latin in DejaVuSans ExtraLight, hanzi in Noto Sans CJK SC, on one baseline — then laid on by ffmpeg. The video models never see text, so it cannot smear or invent it.
* **Music.** MiniMax Music 3 (int8) in ComfyUI: one instrumental take, seed 5077, 46 s, 64 minutes of wall clock. Trimmed to 45 s, then played at 0.861× so it ends with the wordmark. There is no second take on disk.
* **Edit.** 16 beats, 1261 frames: film 941 + cold 36 + heat 36 + close 96 + ending 152.
* **Encode.** x264 crf 15, yuv420p, AAC 192 kbit/s, `+faststart`.

## Notes
* All images and music are AI-generated; the product and the people are fictional.
* An English cut of the same picture exists (`ad_v9_1261f_ann_en.mp4`); only the burned copy differs.
