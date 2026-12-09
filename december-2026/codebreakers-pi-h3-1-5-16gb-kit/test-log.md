# Test log: pi-H3 1.5 4-step on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4 (the pack needs 0.45.0 or newer), node pack ComfyUI-piFlow @ f259c78. Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| pih3_talk_4step_s101 | first-in-group | 418.7 s | 14.5 GB | 75 C | 164 W | pih3_talk_4step_s101__1.mp4 |
| pih3_skate_4step_s202 | first-in-group | 445.2 s | 14.5 GB | 74 C | 165 W | pih3_skate_4step_s202__1.mp4 |
| pih3_kitchen_4step_s303 | first-in-group | 356.5 s | 14.5 GB | 74 C | 145 W | pih3_kitchen_4step_s303__1.mp4 |
| pih3_talk_2step_s101 | first-in-group | 305.5 s | 14.5 GB | 74 C | 149 W | pih3_talk_2step_s101__1.mp4 |
| pih3_skate_2step_s202 | first-in-group | 304.3 s | 14.5 GB | 73 C | 162 W | pih3_skate_2step_s202__1.mp4 |
| pih3_kitchen_2step_s303 | first-in-group | 349.7 s | 14.6 GB | 74 C | 163 W | pih3_kitchen_2step_s303__1.mp4 |

What the numbers say:

- 4 steps: 6.8 min a clip on average (7.0 min, 7.4 min, 5.9 min), each from a fresh ComfyUI start, model loading included: about 6.1x faster than full H3 at 50 steps (41.5 min, same prompts, seeds and size).
- 2 steps: 5.3 min a clip on average (7.8x). Going from 4 to 2 saved only about a minute and a half (87 s): most of what is left is loading, the text encoder and the decode.
- Peak VRAM about 14.5 GB (14,453-14,517 MiB, nvidia-smi) at 4 steps (14.5-14.6 GB (14,485-14,581 MiB, nvidia-smi) at 2), about what full H3 needs; hottest 75 C.
- Clips: 1280x704, 24 fps, 107 frames (4.46 s), with sound. Three prompts (a cafe line, a skate trick, a kitchen flambe), one seed each.

What we found (by eye, a second checker on full-size frames):

- 4 steps against 50, judged by a second checker on full-size frames: as good on the cafe clip, slightly below on the skate and kitchen clips; it followed the skate trick and the camera move into the pan better than 50 steps did.
- The cost at 4 steps: small things change mid-clip (a white speck on her cheek, the skateboard's paint, the pan's colour), and the skate framing loses the rider's head for a moment.
- 2 steps: a see-through skateboard, a chef whose face changes in the flames, the window on the wrong side. Not worth the minute and a half it saves.
- Her line was heard word for word (Whisper) at 50, 4 and 2 steps. One seed per prompt: three samples a setting, not a rate.

Not tested: warm (model already loaded) times, the maker's 1344x768 / 5 s size, their sparse-attention node, first-frame (image-to-video) mode, cards under 16 GB, Linux or Mac.
