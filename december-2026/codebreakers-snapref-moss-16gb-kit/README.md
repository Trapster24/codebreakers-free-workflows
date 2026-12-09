# SnapRef on MOSS-Image Base: one picture, same character

Codebreakers kit, Dec 2026. Free. From our video "pi-H3 1.5 Tested: MiniMax H3 Video in 7 Minutes, Not 41 (16 GB Card)" (the link is on the free page below).

SnapRef Moss PRE1 (ArcAnima, 1 Dec 2026) hands MOSS-Image a picture of a character to keep in new scenes. It is trained on MOSS-Image Base only, so that is what we ran it on. This is the workflow from our test, one reference picture.

## What's in the zip

- `workflows/snapref_moss_base_16gb_api.json`: API workflow, 28 steps, one reference, our tested settings
- `test-log.md`: every run, seconds, peak VRAM, temperature. `prompts.md`: the exact prompts. `AGENT-BRIEF.md`: hand the job to a coding agent. `LICENSE-NOTES.md`.

## How to run it

1. Copy the pack's comfyui_nodes/snapref_moss folder into ComfyUI/custom_nodes (pin 50403066), restart ComfyUI.
2. Put the adapter in ComfyUI/models/snapref_moss.
3. Drag snapref_moss_base_16gb_api.json onto ComfyUI, load your character picture in LoadImage (it expects your_reference.png), write the scene in tags, Run.
4. Use the Advanced node with background 'keep' (or a picture with transparency): the simple node always runs its matting step, which downloads a helper model.

The workflow files are ComfyUI API workflows: drop one on the ComfyUI canvas and it opens like any other workflow; scripts and agents can send it to ComfyUI's /prompt as it is.

## Downloads (not included)

| File | Size | Folder | Link |
|---|---|---|---|
| `moss_image_base_int8_convrot.safetensors` | 5.41 GB | `ComfyUI/models/diffusion_models` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_base_int8_convrot.safetensors |
| `qwen3.5_9b_w4a8_gptq.safetensors` | 7.34 GB | `ComfyUI/models/text_encoders` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors |
| `flux2-vae_small.safetensors` | 0.25 GB | `ComfyUI/models/vae` | https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors |
| `snapref_moss_v1_pre1.safetensors` | 0.36 GB | `ComfyUI/models/snapref_moss` | https://huggingface.co/0ppxnhximxr/SnapRef-Moss-PRE1/resolve/main/snapref_moss_v1_pre1.safetensors |

Total 13.37 GB. Put each file straight in the folder shown, no subfolder.

## Node pack

- ComfyUI-SnapRef-Moss (folder comfyui_nodes/snapref_moss of ArcAnima/SnapRef) by ArcAnima, pinned at 50403066: https://github.com/ArcAnima/SnapRef (Apache-2.0).
- Installing a node pack runs its code: read it first.

## Tested on our card

RTX 4060 Ti 16 GB (165 W stock limit), 64 GB RAM, Windows, ComfyUI 0.46.4 (the pack says 0.43.0 to 0.47.0), node pack ComfyUI-SnapRef-Moss @ 50403066.

- 33.6 s an image with the model loaded (median of 5; 33.1-35.4 s); first image of a session 128 s.
- Peak VRAM 13.1-14.5 GB (13,061-14,501 MiB, nvidia-smi); hottest 75 C. 1024x1024, 28 steps.
- One reference picture (a stylised 3D portrait of our presenter), three scenes (a cafe, a desk, a night street) x 2 seeds.

## What we changed from the maker's workflow

- The pack's own snapref_moss_advanced workflow: strength 1, fidelity 1, skip-layer guidance on layer 22, 28 steps, CFG 4, euler / simple, 1024x1024, its negative prompt.
- Base model int8 and the w4a8 text encoder (theirs: bf16), to fit 16 GB.
- Background 'keep', so the pack's matting helper is never downloaded; one reference picture (their file has two slots); seed 101 fixed; prompt in the pack's tag style.

## What we found

- Same character as the reference on 2 of 6 images (cafe and desk, one seed each), close on 2, different on 2 (both street scenes, full body, small in frame; one of them drew a second woman).
- The reference's 3D look held in 3 of 6; outfit carried over in 2 of 6. No extra limbs in 6 of 6.
- Early days: close-ups held better than full-body scenes. Judged by eye; one reference, two seeds per scene.

Not tested: the bf16 files, two or more reference pictures, the SFT or 4-step MOSS models (the maker says untested), masks, other sizes.

## Licence

- SnapRef Moss PRE1: Apache 2.0 (its Hugging Face tag). MOSS-Image Base and the Comfy-Org files: Apache 2.0. The node code: Apache-2.0.
- Use a face you have the right to use.
- Ours (the workflow files and notes): use and change them; don't resell the kit.

Free page (with the video): https://codebreakers.site/item/workflow-snapref_moss_base_16gb
