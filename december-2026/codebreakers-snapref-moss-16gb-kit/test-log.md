# Test log: SnapRef on MOSS on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4 (the pack says 0.43.0 to 0.47.0), node pack ComfyUI-SnapRef-Moss @ 50403066. Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| snapref_cafe_s101 | first-in-group | 128.4 s | 13.9 GB | 72 C | 164 W | snapref_cafe_s101__1.png |
| snapref_cafe_s202 | warm | 33.6 s | 13.3 GB | 73 C | 164 W | snapref_cafe_s202__1.png |
| snapref_street_s101 | warm | 35.4 s | 14.5 GB | 74 C | 164 W | snapref_street_s101__1.png |
| snapref_street_s202 | warm | 33.1 s | 13.1 GB | 74 C | 164 W | snapref_street_s202__1.png |
| snapref_desk_s101 | warm | 35.1 s | 14.5 GB | 75 C | 165 W | snapref_desk_s101__1.png |
| snapref_desk_s202 | warm | 33.2 s | 13.1 GB | 75 C | 165 W | snapref_desk_s202__1.png |

What the numbers say:

- 33.6 s an image with the model loaded (median of 5; 33.1-35.4 s); first image of a session 128 s.
- Peak VRAM 13.1-14.5 GB (13,061-14,501 MiB, nvidia-smi); hottest 75 C. 1024x1024, 28 steps.
- One reference picture (a stylised 3D portrait of our presenter), three scenes (a cafe, a desk, a night street) x 2 seeds.

What we found (by eye, a second checker on full-size frames):

- Same character as the reference on 2 of 6 images (cafe and desk, one seed each), close on 2, different on 2 (both street scenes, full body, small in frame; one of them drew a second woman).
- The reference's 3D look held in 3 of 6; outfit carried over in 2 of 6. No extra limbs in 6 of 6.
- Early days: close-ups held better than full-body scenes. Judged by eye; one reference, two seeds per scene.

Not tested: the bf16 files, two or more reference pictures, the SFT or 4-step MOSS models (the maker says untested), masks, other sizes.
