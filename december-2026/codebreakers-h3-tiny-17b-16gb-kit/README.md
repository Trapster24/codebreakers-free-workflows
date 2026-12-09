# H3-Tiny 17B: MiniMax H3 pruned, tested on 16 GB

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

H3-Tiny 17B (21 Nov 2026) is MiniMax H3 pruned to 17 billion parameters (first frame or text to video, with sound). This is our full-H3 text-to-video workflow with one change: the model file. Same prompt, seed, size and 50 steps as our full-H3 clips, so any difference is the pruning.

## What's in the zip

- `workflows/minimax_h3_tiny_17b_16gb_api.json`: API workflow, 50 steps, our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. No custom nodes: core ComfyUI.
2. Drag minimax_h3_tiny_17b_16gb_api.json onto ComfyUI, write your prompt in the MiniMaxH3ImageToVideo box, Run.
3. Expect about 35 minutes a clip on a 4060 Ti 16 GB. For speed, the pi-H3 1.5 kit does the full model in about 7.

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `minimax_h3_tiny_17b_fl2va_int8_convrot.safetensors` | 18.08 GB | `ComfyUI/models/diffusion_models` | https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-ComfyUI/resolve/main/minimax_h3_tiny_17b_fl2va_int8_convrot.safetensors |
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | 27.14 GB | `ComfyUI/models/text_encoders` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors |
| `minimax_h3_video_vae_fp16.safetensors` | 5.21 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors |
| `minimax_h3_audio_vae_fp32.safetensors` | 0.61 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors |

Total 51.03 GB. Put each file straight in the folder shown, no subfolder.

## Node pack

None: core ComfyUI only.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4.

- 50 steps: 34.7 min a clip on average (35.3 min, 34.4 min, 34.4 min), each from a fresh ComfyUI start, loading included. Full H3, same workflow and settings: 41.5 min. That is 16 % less time, about a sixth.
- Like for like on the same ComfyUI version (0.46.4), cafe clip: full H3 2,515.1 s, H3-Tiny 2,118.0 s (15.8 % less).
- Peak VRAM about 14.5 GB (14,485-14,517 MiB, nvidia-smi): no saving in memory on this card; hottest 76 C.
- Clips: 1280x704, 24 fps, 107 frames (4.46 s), with sound. Three prompts, one seed each.

## What we changed from the maker's workflow

- Built on our full-H3 workflow (Comfy-Org's MiniMax H3 text-to-video workflow with the int8 text encoder and the fp16 video VAE that fit 16 GB); only the diffusion model file changed.
- 50 steps, euler, simple schedule, flow shift 12 video / 3 audio, BasicGuider (H3 is CFG-distilled).
- Size 1280x704, 107 frames (4.46 s at 24 fps); the official 5 s is 124 frames at a 768 short edge.

## What we found

- Picture, judged by a second checker on full-size frames: as good as full H3 on the cafe and kitchen clips, better on the skate clip (fewer smeared frames, partly because it shows less motion blur). In 0 of 3 clips was it worse.
- Following the prompt: as good on two, slightly below on the kitchen clip (one cook in the background where two were asked for). Both models missed the same things (the board flip, the crane into the pan).
- Same seed is not the same picture: a close variant on the cafe clip, a different shot on the skate clip. Her line heard word for word. Three samples, one seed each.

Not tested: the 14B build (reference-to-video only; downloaded, not run), first-frame mode, warm times, cards under 16 GB, other sizes.

## Licence

- MiniMax H3 Community licence. It grants no rights in the United Kingdom, the European Union, the United States or South Korea, and that includes the outputs: if you are in one of those places, this licence does not let you use the model or what it makes (MiniMax says to contact them for a licence). Elsewhere, read its terms before you use it. H3-Tiny's repo carries the same MiniMax H3 Community licence (LICENSE-MiniMax-H3).
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-minimax_h3_tiny_17b_16gb
