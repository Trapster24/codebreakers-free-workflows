# Test log: MOSS-Image 4-step on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.43.2 (also loads on 0.46.4). Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| moss_face_m4_s101 | first-in-group | 43.0 s | 12.9 GB | 60 C | 132 W | moss_face_m4_s101__1.png |
| moss_face_m4_s202 | warm | 2.6 s | 12.9 GB | 67 C | 165 W | moss_face_m4_s202__1.png |
| moss_face_m4_s303 | warm | 2.6 s | 12.9 GB | 68 C | 164 W | moss_face_m4_s303__1.png |
| moss_sign_m4_s101 | warm | 3.8 s | 13.2 GB | 68 C | 136 W | moss_sign_m4_s101__1.png |
| moss_sign_m4_s202 | warm | 2.5 s | 13.3 GB | 69 C | 164 W | moss_sign_m4_s202__1.png |
| moss_sign_m4_s303 | warm | 2.6 s | 13.3 GB | 70 C | 165 W | moss_sign_m4_s303__1.png |
| moss_market_m4_s101 | warm | 3.6 s | 13.2 GB | 68 C | 126 W | moss_market_m4_s101__1.png |
| moss_market_m4_s202 | warm | 2.5 s | 13.3 GB | 70 C | 165 W | moss_market_m4_s202__1.png |
| moss_market_m4_s303 | warm | 2.6 s | 13.3 GB | 70 C | 165 W | moss_market_m4_s303__1.png |
| moss_hands_m4_s101 | warm | 3.7 s | 13.2 GB | 69 C | 135 W | moss_hands_m4_s101__1.png |
| moss_hands_m4_s202 | warm | 2.5 s | 13.3 GB | 71 C | 165 W | moss_hands_m4_s202__1.png |
| moss_hands_m4_s303 | warm | 2.6 s | 13.3 GB | 70 C | 165 W | moss_hands_m4_s303__1.png |

What the numbers say:

- 2.6 s an image with the model loaded (median of 11; 2.5-3.8 s), against 47.0 s at 50 steps on the same card and size: about 18x faster.
- First image of a session, loading included: 43 s. Peak VRAM 12.9-13.3 GB (12,867-13,315 MiB, nvidia-smi); hottest 71 C.
- 1344x768, 4 prompts x 3 seeds (a face, a bakery sign with lettering, a night market, hands kneading dough): 12 of 12 images, 0 broken.

What we found (by eye, a second checker on full-size frames):

- Not a faster copy: the same seed gives a different picture at 4 steps (0 of 12 the same, 6 of 12 close variants).
- Lettering: the shop sign 'FRESH BREAD DAILY' was right on 2 of 3 seeds (seed 101 read 'FRESH BRAD DAILY'); 50 steps got 3 of 3.
- Hands: the baker's ring hand had three fingers on 3 of 3 seeds at 4 steps (four at 50 steps). No extra or fused fingers anywhere.
- Faces read older and more wrinkled than at 50 steps. Use it to try prompts; make the keeper at 50 steps.

Not tested: the bf16 model, 2848x1600, the prompt upsampler, cards under 16 GB.
