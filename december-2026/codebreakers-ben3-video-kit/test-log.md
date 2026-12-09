# Test log: BEN3 for video on an RTX 4060 Ti 16 GB

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4, node pack ComfyUI-BEN3 @ cfce04a. Seconds = ComfyUI's own execution time (/history), each batch on a freshly started engine; peaks sampled with nvidia-smi.

| Run | Load | ComfyUI exec | Peak VRAM | Max temp | Peak power | Output |
|---|---|---|---|---|---|---|
| ben3_cafe | first-in-group | 19.4 s | 6.4 GB | 67 C | 139 W | ben3_cafe__1.mp4, ben3_cafe__2.mp4 |
| ben3_skate | warm | 17.0 s | 6.4 GB | 63 C | 139 W | ben3_skate__1.mp4, ben3_skate__2.mp4 |
| ben3_kitchen | warm | 17.2 s | 6.4 GB | 69 C | 141 W | ben3_kitchen__1.mp4, ben3_kitchen__2.mp4 |
| ben3_astra | warm | 17.1 s | 6.4 GB | 70 C | 141 W | ben3_astra__1.mp4, ben3_astra__2.mp4 |

What the numbers say:

- 17.0-19.4 s for a 107-frame clip at 1280 wide (0.16-0.18 s a frame); the first clip includes loading.
- Peak VRAM about 6.4 GB (6,397 MiB, nvidia-smi); hottest 70 C. Four clips: a curly-haired woman by a rainy window, a skate trick, a kitchen flambe, a presenter talking in a lab.

What we found (by eye, a second checker on full-size frames):

- Presenter talking in a lab: clean enough to use as it came (1 of 4 clips usable as is).
- Cafe and skate: usable with a tidy-up. The cafe cut-out kept the table, lamp and flowers, and they flicker; curls were followed but thin loose ends were lost. The skate clip lost the motion-blurred fingers and most of the board in one frame.
- Kitchen: not usable for compositing. A pot on the stove pops in and out between frames; the pan came out see-through.
- Edges are soft (grey), not a hard cut; no coloured fringe seen in 4 of 4.

Not tested: clips longer than 107 frames or wider than 1280, other image sizes, a hard (binary) matte, the maker's own video tool outside ComfyUI.
