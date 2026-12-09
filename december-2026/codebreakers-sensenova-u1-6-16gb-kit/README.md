# SenseNova U1.6: 50 steps and the 8-step LoRA on 16 GB

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

SenseNova U1.6 (8B, Apache 2.0, in ComfyUI since 24 Nov 2026) is a full image generator. Two workflows from our test on one RTX 4060 Ti 16 GB: the official 50 steps at CFG 4, and the 8-step LoRA at CFG 1.

## What's in the zip

- `workflows/sensenova_u1_6_50step_16gb_api.json`: API workflow, 50 steps, CFG 4, our tested settings
- `workflows/sensenova_u1_6_8step_16gb_api.json`: API workflow, 8-step LoRA, CFG 1, our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. Needs ComfyUI 0.46 or newer. No custom nodes.
2. Drag sensenova_u1_6_8step_16gb_api.json (fast) or sensenova_u1_6_50step_16gb_api.json onto ComfyUI, change the prompt, Run.
3. For the full template (prompt expander, self-correction): Comfy's template browser, image_sensenova_u16_t2i.

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `sensenova_u1.6_8b_mot_int8_convrot.safetensors` | 17.63 GB | `ComfyUI/models/checkpoints` | https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors |
| `sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors` | 0.81 GB | `ComfyUI/models/loras` | https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors |

Total 18.44 GB. Put each file straight in the folder shown, no subfolder.

## Node pack

None: core ComfyUI only.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4.

- 50 steps, CFG 4: 22.9 s an image with the model loaded (median); first image of a session 69 s.
- 8-step LoRA, CFG 1: 2.4 s an image with the model loaded (median); first image 16 s.
- Peak VRAM 12.6-13.5 GB (12,573-13,469 MiB, nvidia-smi); hottest 74 C.
- 1344x768, 4 prompts x 3 seeds at each speed: 24 of 24 images. For scale on the same card and prompts: MOSS-Image 50 steps 47.0 s, Qwen-Image 2.1 at 25 steps about 19.6 s.

## What we changed from the maker's workflow

- Built as the plain branch of the official template image_sensenova_u16_t2i (checkpoint, prompt, empty negative, latent, KSampler euler/simple, decode). It is a rebuild of that branch, not the template file.
- The template's self-correction loop (the model checks its own picture and redraws, up to 5 rounds) and its prompt expander (a second text model rewrites your prompt) are OFF, so every model in our test got the same raw prompt. Turn them on in the template if you want them.
- Size 1344x768 to match the other image models we ran (the template's default is about 4 MP, 4:3). Steps and CFG are the template's own: 50 / CFG 4, and 8 / CFG 1 with the LoRA at 1.0.

## What we found

- Lettering: every asked-for phrase right on all 6 sign images, at 50 steps and at 8 steps. One 8-step image added four extra small signs in gibberish.
- Hands: no extra, fused or missing fingers in 6 of 6. Faces fit the description in 6 of 6; at 50 steps the pupils were smudged at 3x zoom, at 8 steps the skin was smooth with no pores.
- Where it loses: fine detail. Skin, hands and the market crowd came out softer than MOSS-Image and Qwen-Image 2.1 on the same prompts and seeds.
- Same seed, 50 vs 8 steps: a different picture in 12 of 12 pairs, the same broad layout in 11.

Not tested: the template's self-correction loop and prompt expander, its 4 MP default size, the bf16 model, cards under 16 GB.

## Licence

- SenseNova U1.6: Apache 2.0 (Comfy-Org's repo tag).
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-sensenova_u1_6_16gb
