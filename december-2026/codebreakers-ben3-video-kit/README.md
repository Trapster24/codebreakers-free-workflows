# BEN3 background removal on video, frame by frame

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

BEN3 (Prama LLC, 1 Dec 2026, 465 MB) removes backgrounds. The ComfyUI pack does still pictures, so this workflow feeds it a video frame by frame: load a clip, cut out every frame, save the cut-out on green and the black-and-white matte as two videos.

## What's in the zip

- `workflows/ben3_video_frame_by_frame_api.json`: API workflow, 107 frames, batch 4, our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. Install ComfyUI-BEN3 (pin cfce04a). It needs transformers 4.56 or newer (with DINOv3) and opencv-python; check your ComfyUI's Python before you install anything.
2. Put ben3.pth in ComfyUI/models/background_removal and pick it in the loader. Do not pick an 'auto:' entry: those download a copy from somewhere else.
3. Drag ben3_video_frame_by_frame_api.json onto ComfyUI, load your clip (it expects your_clip.mp4), Run. Two videos come out: cut-out on green and the matte.
4. Our clips had no sound in the output; add the original audio back in your editor.

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `ben3.pth` | 0.46 GB | `ComfyUI/models/background_removal` | https://huggingface.co/PramaLLC/BEN3/resolve/main/ben3.pth |

Total 0.46 GB. Put each file straight in the folder shown, no subfolder.

## Node pack

- ComfyUI-BEN3 by yebisu0529-ship-it, pinned at cfce04a: https://github.com/yebisu0529-ship-it/ComfyUI-BEN3 (MIT).
- Installing a node pack runs its code: read it first.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4, node pack ComfyUI-BEN3 @ cfce04a.

- 17.0-19.4 s for a 107-frame clip at 1280 wide (0.16-0.18 s a frame); the first clip includes loading.
- Peak VRAM about 6.4 GB (6,397 MiB, nvidia-smi); hottest 70 C. Four clips: a curly-haired woman by a rainy window, a skate trick, a kitchen flambe, a presenter talking in a lab.

## What we changed from the maker's workflow

- Our own chain around the pack's two nodes (the pack has no video mode): LoadVideo, GetVideoComponents, BEN3 Remove Background, two CreateVideo + SaveVideo (cut-out on green, matte).
- Loader: the local ben3.pth, precision auto, image size 1024; batch 4 frames at a time; 24 fps out.

## What we found

- Presenter talking in a lab: clean enough to use as it came (1 of 4 clips usable as is).
- Cafe and skate: usable with a tidy-up. The cafe cut-out kept the table, lamp and flowers, and they flicker; curls were followed but thin loose ends were lost. The skate clip lost the motion-blurred fingers and most of the board in one frame.
- Kitchen: not usable for compositing. A pot on the stove pops in and out between frames; the pan came out see-through.
- Edges are soft (grey), not a hard cut; no coloured fringe seen in 4 of 4.

Not tested: clips longer than 107 frames or wider than 1280, other image sizes, a hard (binary) matte, the maker's own video tool outside ComfyUI.

## Licence

- BEN3: MIT for the code and the released model, 'subject to applicable third-party licensing terms'. Its encoder is Meta's DINOv3 and comes under Meta's DINOv3 terms: read them, they travel with copies and rule out some uses.
- ComfyUI-BEN3 node pack: MIT.
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-ben3_video_frame_by_frame_16gb
