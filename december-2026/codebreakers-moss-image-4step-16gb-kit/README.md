# MOSS-Image in 4 steps: the 4-step LoRA on 16 GB

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

The MOSS-SFT 4-step LoRA (lvladikov, 19 Nov 2026) takes MOSS-Image (OpenMOSS, Apache 2.0) from 50 steps to 4. This is the text-to-image workflow we ran on one RTX 4060 Ti 16 GB.

## What's in the zip

- `workflows/moss_image_4step_lora_16gb_api.json`: API workflow, 4 steps + LoRA, our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. No custom nodes: core ComfyUI.
2. Drag moss_image_4step_lora_16gb_api.json onto ComfyUI, change the prompt, Run.
3. Use it to try prompts fast; make the keeper at 50 steps (the plain MOSS-Image workflow on the site).

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `moss_image_sft_int8_convrot.safetensors` | 5.41 GB | `ComfyUI/models/diffusion_models` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors |
| `moss_sft_4step_rank_64_lora_comfyui.safetensors` | 0.59 GB | `ComfyUI/models/loras` | https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/resolve/main/moss_sft_4step_rank_64_lora_comfyui.safetensors |
| `qwen3.5_9b_w4a8_gptq.safetensors` | 7.34 GB | `ComfyUI/models/text_encoders` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors |
| `flux2-vae_small.safetensors` | 0.25 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors |

Total 13.60 GB. Put each file straight in the folder shown, no subfolder.

## Node pack

None: core ComfyUI only.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.43.2 (also loads on 0.46.4).

- 2.6 s an image with the model loaded (median of 11; 2.5-3.8 s), against 47.0 s at 50 steps on the same card and size: about 18x faster.
- First image of a session, loading included: 43 s. Peak VRAM 12.9-13.3 GB (12,867-13,315 MiB, nvidia-smi); hottest 71 C.
- 1344x768, 4 prompts x 3 seeds (a face, a bakery sign with lettering, a night market, hands kneading dough): 12 of 12 images, 0 broken.

## What we changed from the maker's workflow

- Settings are the LoRA maker's own: LoRA 1.0, CFG 1 (BasicGuider, no negative), euler, sigmas 1.0 / 0.91 / 0.717 / 0.024 / 0.0.
- Their default loads the bf16 model at 2848x1600; we ran the int8 file at 1344x768 to match our 50-step MOSS numbers.
- Prompt upsampler off.

## What we found

- Not a faster copy: the same seed gives a different picture at 4 steps (0 of 12 the same, 6 of 12 close variants).
- Lettering: the shop sign 'FRESH BREAD DAILY' was right on 2 of 3 seeds (seed 101 read 'FRESH BRAD DAILY'); 50 steps got 3 of 3.
- Hands: the baker's ring hand had three fingers on 3 of 3 seeds at 4 steps (four at 50 steps). No extra or fused fingers anywhere.
- Faces read older and more wrinkled than at 50 steps. Use it to try prompts; make the keeper at 50 steps.

Not tested: the bf16 model, 2848x1600, the prompt upsampler, cards under 16 GB.

## Licence

- MOSS-Image (OpenMOSS) and the Comfy-Org files: Apache 2.0. The 4-step LoRA: Apache 2.0 (its Hugging Face tag).
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-moss_image_4step_lora_16gb
