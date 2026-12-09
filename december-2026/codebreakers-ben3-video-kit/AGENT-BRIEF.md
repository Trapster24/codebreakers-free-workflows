# Agent brief: run 'BEN3 background removal on video, frame by frame' on this machine

You are driving a local ComfyUI through its HTTP API. Work from this folder. One job at a time.

1. Check ComfyUI answers: `curl -s http://127.0.0.1:8188/system_stats`. If not, ask the user to start it; do not start or restart it yourself unless they say so.
2. Check the node pack: `curl -s http://127.0.0.1:8188/object_info` and look for BEN3ModelLoader, BEN3RemoveBackground. Missing = tell the user which pack (README, 'Node pack') and get their yes before installing: it runs third-party code.
3. Check the model files: README 'Downloads' lists each file, its size and its folder. Missing files: tell the user the total size and get their yes before downloading (official links only, from the README).
4. Inputs: upload the user's file with `curl -F image=@<file> http://127.0.0.1:8188/upload/image` and put the returned name in the loader.
5. Queue: send `{"prompt": <the JSON in workflows/ben3_video_frame_by_frame_api.json>}` to `POST http://127.0.0.1:8188/prompt`, change only the prompt text (if it has one), the input file name (if it has one) and, if asked, the seed. Poll `GET /history/<prompt_id>` until it is done; the file lands in ComfyUI's output folder under `Codebreakers/`.
6. Report the output path and the time from /history. Our times on an RTX 4060 Ti 16 GB are in test-log.md: tell the user the expected time before a long run.

Rules: keep the tested settings unless the user asks. Licence: BEN3 code MIT; its encoder comes under Meta's DINOv3 terms.
