# Agent brief: run 'H3-Tiny 17B: MiniMax H3 pruned, tested on 16 GB' on this machine

You are driving a local ComfyUI through its HTTP API. Work from this folder. One job at a time.

1. Check ComfyUI answers: `curl -s http://127.0.0.1:8188/system_stats`. If not, ask the user to start it; do not start or restart it yourself unless they say so.
2. No node pack needed (core ComfyUI).
3. Check the model files: README 'Downloads' lists each file, its size and its folder. Missing files: tell the user the total size and get their yes before downloading (official links only, from the README).
4. Inputs: none; only the prompt changes.
5. Queue: send `{"prompt": <the JSON in workflows/minimax_h3_tiny_17b_16gb_api.json>}` to `POST http://127.0.0.1:8188/prompt`, change only the prompt text (if it has one), the input file name (if it has one) and, if asked, the seed. Poll `GET /history/<prompt_id>` until it is done; the file lands in ComfyUI's output folder under `Codebreakers/`.
6. Report the output path and the time from /history. Our times on an RTX 4060 Ti 16 GB are in test-log.md: tell the user the expected time before a long run.

Rules: keep the tested settings unless the user asks. Licence first: MiniMax H3 Community licence: no rights in the UK, the EU, the US or South Korea, outputs included. If the user is in one of those places, stop and tell them.
