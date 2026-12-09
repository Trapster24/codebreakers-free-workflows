# pi-H3 1.5: MiniMax H3 video in 4 steps on 16 GB

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

pi-H3 1.5 (Lakonik, 2 Dec 2026) is a pair of speed-up adapters for MiniMax H3: video with sound in 2 or 4 steps instead of 50. This is the text-to-video workflow we ran on one RTX 4060 Ti 16 GB, at 4 steps (our pick), with the 2-step version beside it.

## What's in the zip

- `workflows/pi_h3_1_5_4step_16gb_api.json`: API workflow, 4 steps (our pick), our tested settings
- `workflows/pi_h3_1_5_2step_16gb_api.json`: API workflow, 2 steps (tested, not our pick), our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. Install the ComfyUI-piFlow node pack (pin f259c78), restart ComfyUI.
2. Put the adapters straight in ComfyUI/models/loras (the API file names them without a subfolder).
3. Drag pi_h3_1_5_4step_16gb_api.json onto ComfyUI, write your prompt in the MiniMaxH3ImageToVideo box (keep the integrated_multimodal_description / overall_soundscape / non_diegetic_music layout), Run.
4. For 2 steps: load the 2-step file (adapter + steps 2). We would not: it saved about 1.5 min a clip and lost quality.

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | 20.97 GB | `ComfyUI/models/diffusion_models` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors |
| `pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors` | 2.19 GB | `ComfyUI/models/loras` | https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors |
| `pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors` (optional) | 2.19 GB | `ComfyUI/models/loras` | https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors |
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | 27.14 GB | `ComfyUI/models/text_encoders` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors |
| `minimax_h3_video_vae_fp16.safetensors` | 5.21 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors |
| `minimax_h3_audio_vae_fp32.safetensors` | 0.61 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors |

Total 56.12 GB without the optional file. Put each file straight in the folder shown, no subfolder.

## Node pack

- ComfyUI-piFlow by Lakonik, pinned at f259c78: https://github.com/Lakonik/ComfyUI-piFlow (Apache-2.0).
- Installing a node pack runs its code: read it first.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4 (the pack needs 0.45.0 or newer), node pack ComfyUI-piFlow @ f259c78.

- 4 steps: 6.8 min a clip on average (7.0 min, 7.4 min, 5.9 min), each from a fresh ComfyUI start, model loading included: about 6.1x faster than full H3 at 50 steps (41.5 min, same prompts, seeds and size).
- 2 steps: 5.3 min a clip on average (7.8x). Going from 4 to 2 saved only about a minute and a half (87 s): most of what is left is loading, the text encoder and the decode.
- Peak VRAM about 14.5 GB (14,453-14,517 MiB, nvidia-smi) at 4 steps (14.5-14.6 GB (14,485-14,581 MiB, nvidia-smi) at 2), about what full H3 needs; hottest 75 C.
- Clips: 1280x704, 24 fps, 107 frames (4.46 s), with sound. Three prompts (a cafe line, a skate trick, a kitchen flambe), one seed each.

## What we changed from the maker's workflow

- Their sparse-attention node (sol-attn) is left out: dense attention. Their own notes say the built-in one visibly degrades quality; the faster Spark route needs a prebuilt binary we did not install.
- Size 1280x704, 107 frames (4.46 s at 24 fps) to match our full-H3 clips; their default is 1344x768, 5 s.
- Text encoder qwen3vl int8 (their nvfp4 build is for RTX 50-series cards) and the fp16 video VAE (theirs: the int8 one). With DWD Decode the video VAE only sets up the latent.
- Steps 4 (their file opens on 2); seed 101 fixed (theirs 42, randomised); our prompt.

## What we found

- 4 steps against 50, judged by a second checker on full-size frames: as good on the cafe clip, slightly below on the skate and kitchen clips; it followed the skate trick and the camera move into the pan better than 50 steps did.
- The cost at 4 steps: small things change mid-clip (a white speck on her cheek, the skateboard's paint, the pan's colour), and the skate framing loses the rider's head for a moment.
- 2 steps: a see-through skateboard, a chef whose face changes in the flames, the window on the wrong side. Not worth the minute and a half it saves.
- Her line was heard word for word (Whisper) at 50, 4 and 2 steps. One seed per prompt: three samples a setting, not a rate.

Not tested: warm (model already loaded) times, the maker's 1344x768 / 5 s size, their sparse-attention node, first-frame (image-to-video) mode, cards under 16 GB, Linux or Mac.

## Licence

- MiniMax H3 Community licence. It grants no rights in the United Kingdom, the European Union, the United States or South Korea, and that includes the outputs: if you are in one of those places, this licence does not let you use the model or what it makes (MiniMax says to contact them for a licence). Elsewhere, read its terms before you use it. pi-H3's adapters come under the same MiniMax H3 Community licence (their LICENSE.md).
- ComfyUI-piFlow node pack: Apache-2.0.
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-pi_h3_1_5_4step_16gb
