# Test log: SenseNova U1.6 on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4. Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| sn_face_m50_s101 | first-in-group | 68.9 s | 12.6 GB | 70 C | 162 W | sn_face_m50_s101__1.png |
| sn_face_m50_s202 | warm | 23.0 s | 12.6 GB | 72 C | 162 W | sn_face_m50_s202__1.png |
| sn_face_m50_s303 | warm | 22.9 s | 12.6 GB | 73 C | 162 W | sn_face_m50_s303__1.png |
| sn_sign_m50_s101 | warm | 27.5 s | 13.4 GB | 73 C | 162 W | sn_sign_m50_s101__1.png |
| sn_sign_m50_s202 | warm | 22.9 s | 13.0 GB | 73 C | 162 W | sn_sign_m50_s202__1.png |
| sn_sign_m50_s303 | warm | 22.9 s | 13.0 GB | 74 C | 162 W | sn_sign_m50_s303__1.png |
| sn_market_m50_s101 | warm | 27.0 s | 13.2 GB | 73 C | 162 W | sn_market_m50_s101__1.png |
| sn_market_m50_s202 | warm | 22.9 s | 13.0 GB | 74 C | 162 W | sn_market_m50_s202__1.png |
| sn_market_m50_s303 | warm | 23.0 s | 13.0 GB | 74 C | 162 W | sn_market_m50_s303__1.png |
| sn_hands_m50_s101 | warm | 26.8 s | 13.4 GB | 74 C | 162 W | sn_hands_m50_s101__1.png |
| sn_hands_m50_s202 | warm | 22.9 s | 13.0 GB | 74 C | 162 W | sn_hands_m50_s202__1.png |
| sn_hands_m50_s303 | warm | 22.9 s | 13.0 GB | 74 C | 162 W | sn_hands_m50_s303__1.png |
| sn_face_l8_s101 | first-in-group | 16.1 s | 13.5 GB | 64 C | 125 W | sn_face_l8_s101__1.png |
| sn_face_l8_s202 | warm | 2.2 s | 13.0 GB | 65 C | 95 W | sn_face_l8_s202__1.png |
| sn_face_l8_s303 | warm | 2.4 s | 13.0 GB | 53 C | 79 W | sn_face_l8_s303__1.png |
| sn_sign_l8_s101 | warm | 5.8 s | 13.0 GB | 66 C | 146 W | sn_sign_l8_s101__1.png |
| sn_sign_l8_s202 | warm | 2.2 s | 13.0 GB | 66 C | 94 W | sn_sign_l8_s202__1.png |
| sn_sign_l8_s303 | warm | 2.4 s | 13.0 GB | 52 C | 144 W | sn_sign_l8_s303__1.png |
| sn_market_l8_s101 | warm | 5.9 s | 13.0 GB | 65 C | 95 W | sn_market_l8_s101__1.png |
| sn_market_l8_s202 | warm | 2.2 s | 13.0 GB | 51 C | 102 W | sn_market_l8_s202__1.png |
| sn_market_l8_s303 | warm | 2.4 s | 13.0 GB | 53 C | 137 W | sn_market_l8_s303__1.png |
| sn_hands_l8_s101 | warm | 5.9 s | 12.9 GB | 66 C | 101 W | sn_hands_l8_s101__1.png |
| sn_hands_l8_s202 | warm | 2.2 s | 12.9 GB | 54 C | 151 W | sn_hands_l8_s202__1.png |
| sn_hands_l8_s303 | warm | 2.4 s | 12.9 GB | 67 C | 160 W | sn_hands_l8_s303__1.png |

What the numbers say:

- 50 steps, CFG 4: 22.9 s an image with the model loaded (median); first image of a session 69 s.
- 8-step LoRA, CFG 1: 2.4 s an image with the model loaded (median); first image 16 s.
- Peak VRAM 12.6-13.5 GB (12,573-13,469 MiB, nvidia-smi); hottest 74 C.
- 1344x768, 4 prompts x 3 seeds at each speed: 24 of 24 images. For scale on the same card and prompts: MOSS-Image 50 steps 47.0 s, Qwen-Image 2.1 at 25 steps about 19.6 s.

What we found (by eye, a second checker on full-size frames):

- Lettering: every asked-for phrase right on all 6 sign images, at 50 steps and at 8 steps. One 8-step image added four extra small signs in gibberish.
- Hands: no extra, fused or missing fingers in 6 of 6. Faces fit the description in 6 of 6; at 50 steps the pupils were smudged at 3x zoom, at 8 steps the skin was smooth with no pores.
- Where it loses: fine detail. Skin, hands and the market crowd came out softer than MOSS-Image and Qwen-Image 2.1 on the same prompts and seeds.
- Same seed, 50 vs 8 steps: a different picture in 12 of 12 pairs, the same broad layout in 11.

Not tested: the template's self-correction loop and prompt expander, its 4 MP default size, the bf16 model, cards under 16 GB.
