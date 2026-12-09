# Test log: H3-Tiny 17B on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4. Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| h3tiny17_talk_50s_s101 | first-in-group | 2118.0 s | 14.5 GB | 76 C | 165 W | h3tiny17_talk_50s_s101__1.mp4 |
| h3tiny17_skate_50s_s202 | first-in-group | 2062.7 s | 14.5 GB | 76 C | 165 W | h3tiny17_skate_50s_s202__1.mp4 |
| h3tiny17_kitchen_50s_s303 | first-in-group | 2062.3 s | 14.5 GB | 76 C | 166 W | h3tiny17_kitchen_50s_s303__1.mp4 |

What the numbers say:

- 50 steps: 34.7 min a clip on average (35.3 min, 34.4 min, 34.4 min), each from a fresh ComfyUI start, loading included. Full H3, same workflow and settings: 41.5 min. That is 16 % less time, about a sixth.
- Like for like on the same ComfyUI version (0.46.4), cafe clip: full H3 2,515.1 s, H3-Tiny 2,118.0 s (15.8 % less).
- Peak VRAM about 14.5 GB (14,485-14,517 MiB, nvidia-smi): no saving in memory on this card; hottest 76 C.
- Clips: 1280x704, 24 fps, 107 frames (4.46 s), with sound. Three prompts, one seed each.

What we found (by eye, a second checker on full-size frames):

- Picture, judged by a second checker on full-size frames: as good as full H3 on the cafe and kitchen clips, better on the skate clip (fewer smeared frames, partly because it shows less motion blur). In 0 of 3 clips was it worse.
- Following the prompt: as good on two, slightly below on the kitchen clip (one cook in the background where two were asked for). Both models missed the same things (the board flip, the crane into the pan).
- Same seed is not the same picture: a close variant on the cafe clip, a different shot on the skate clip. Her line heard word for word. Three samples, one seed each.

Not tested: the 14B build (reference-to-video only; downloaded, not run), first-frame mode, warm times, cards under 16 GB, other sizes.
