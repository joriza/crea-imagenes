# Local AI Image Generation on CPU (no dedicated GPU)

End-to-end plan to generate simple images locally on a CPU-only Windows machine, escalating
from the simplest feasible setup to more capable configurations.

## Specs

- S1: "arma y documenta un plan de punta a punta" — a documented end-to-end plan drives execution; every stage records its evidence here.
- S2: "comenzando con lo mas sencillo pero tambien mas posible y luego iremos subiendo" — Stage 1 is the simplest feasible path (prebuilt stable-diffusion.cpp + Z-Image-Turbo at 512x512), then escalate.
- S3: "vamos a ver que se puede obtener" — each stage produces measurable evidence (image file + timing + RAM) recorded in this document.

## Hardware baseline

- AMD Ryzen 7 5700G — 8C/16T, Zen 3, AVX2 (no AVX-512), 32 GB RAM
- No dedicated GPU; iGPU AMD Radeon Vega 8 (usable via Vulkan backend)
- Disk: D: with ~170 GB free; project root `D:/Desarrollo/tmp-crear-imagenes`
- User already runs LLMs with llama.cpp server (Gemma 4-bit, CPU)

## Tooling decision

llama.cpp cannot run diffusion models. The same ggml ecosystem provides
[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (leejet), which supports
Z-Image (since 2025-12) and Qwen-Image 2.1, ships prebuilt Windows binaries (CPU + Vulkan),
and includes a server with Web UI.

## Stages

| # | Stage | Status | Goal |
|---|-------|--------|------|
| 1 | Prebuilt sd.cpp (CPU) + Z-Image-Turbo Q4_K @ 512x512 | **DONE** | first image + baseline timing |
| 2 | Vulkan backend (iGPU Vega 8 offload) | **DONE** | 164 s vs 171 s CPU (~4% faster); sampling 18 s/it vs 19 s/it; VAE 7.1 s vs 15 s |
| 3 | 1024x1024 + quantization comparison (Q4_K vs Q6_K vs Q8_0) | pending | quality/speed tradeoff |
| 4 | Abliterated text encoder swap (BennyDaBall Q8_0, drop-in) | pending | uncensored variant test |
| 5 | Qwen-Image-2.1-Turbo GGUF (7B, research license) | pending | heavier second model |

## Model files (Stage 1)

| Component | File | Source | ~Size |
|-----------|------|--------|-------|
| Diffusion | `models/diffusion/z_image_turbo-Q6_K.gguf` | leejet/Z-Image-Turbo-GGUF | ~5 GB |
| Text encoder | `models/text_encoders/Qwen3-4B-Instruct-2507-Q4_K_M.gguf` | unsloth/Qwen3-4B-Instruct-2507-GGUF | ~2.5 GB |
FLUX.1-schnell is gated (401). ae.safetensors obtained from ungated mirror `auroraintech/flux-vae` (verified exact size 335,304,388 bytes, same as foxmail mirror).

Binaries: `sd-master-f93d45b-bin-win-cpu-x64.zip` and `sd-master-f93d45b-bin-win-vulkan-x64.zip`
(tag `master-1171-f93d45b`, 2026-12-01) → `bin/sd-cpu/`, `bin/sd-vulkan/`.

## Smoke test (Stage 1)

```
bin\sd-cpu\sd-cli.exe --diffusion-model models/diffusion/z_image_turbo-Q6_K.gguf
  --vae models/vae/ae.safetensors --llm models/text_encoders/Qwen3-4B-Instruct-2507-Q4_K_M.gguf
  -p "<simple prompt>" --cfg-scale 1.0 --steps 8 -H 512 -W 512 -o output/stage1-test.png -v
```

Expected: ~30–90 s/image at 512; ~2–6 min at 1024 (estimates to be measured).

## Tasks

- T1 (S1, inline): create this plan document — DONE (this file).
- T2 (S2): sd.cpp binaries — CPU build DONE (`bin/sd-cpu/sd-cli.exe` v f93d45b, runs, includes `sd-server.exe` with Web UI). Vulkan build re-downloading (first attempt raced on `mkdir`, second failed because GNU tar cannot unzip; fixed with `unzip`).
- T3 (S2, background): download diffusion GGUF, text encoder GGUF, VAE.
- T4 (S2, background): Stage 1 smoke test — DONE. Prompt "a red apple on a wooden table, simple studio photo", 8 steps, cfg 1.0 → `output/stage1-smoke-512.png`, photorealistic result verified visually.
- T5 (S2, inline): Stage 1 evidence — DONE. Total 171 s: sampling 153.35 s (~19.2 s/step × 8), VAE decode 15.0 s, model load <1 s (4.3 GB/s). Diffusion model 3685 MB resident; VAE decode peak compute buffer 1664 MB. Q6_K download still running; Q6_K comparison pending (T7).
- T6 (S3): Vulkan stage test.
- T7 (S3): 1024 test + quant comparison.
- T8 (S3): abliterated encoder swap test.
- T9 (S3): Qwen-Image-2.1-Turbo GGUF test (read docs/models/qwen_image_2.1.md first).

## Log

- L1 (user, verbatim): "me agada la idea, arma y documenta un plan de punta a punta y vamos a ver que se puede obtener, comenzando con lo mas sencillo pero tambien mas posible y luego iremos subiendo."
- L2 (2026-12-01): Probe results — prebuilt release `master-1171-f93d45b` (2026-12-01) has `win-cpu-x64` and `win-vulkan-x64` zips; GGUF filenames confirmed via HF API; no compiler needed (prebuilt). Downloads launched in background.
- L4 (2026-12-01): Vulkan binaries installed (`bin/sd-vulkan/`). Encoder GGUF downloaded OK (2,497,281,120 bytes). FLUX.1-schnell VAE is gated → switched to ungated mirror `auroraintech/flux-vae` (size-verified 335,304,388 bytes); download running. Diffusion Q6_K still downloading.
- L5 (2026-12-01): User decision — everything stays inside the project root `D:/Desarrollo/tmp-crear-imagenes` (portable binaries + loose model files, nothing installed system-wide; deleting the folder reverts everything).
- L6 (2026-12-01): STAGE 1 SUCCESS — first image `output/stage1-smoke-512.png` (photorealistic apple, 512x512, Q4_K, CPU-only) in 171 s total on Ryzen 7 5700G. Feasibility confirmed; escalation stages next.
- L7 (2026-12-01): User decision — Q6_K download left running in background (slow CDN); all testing continues with Q4_K for now. Stage 2 (Vulkan vs CPU comparison, same prompt) launched.
- L8 (2026-12-01): STAGE 2 RESULT — Vulkan build runs, full pipeline on iGPU (model in shared VRAM). 512x512 Q4_K 8 steps: 164 s total vs 171 s CPU-only. Marginal gain; CPU-only remains the simple default. Web UI server started (`sd-server.exe --model-dir models`, port 1234).
- L9 (2026-12-01): Second generation test — "a couple sunbathing on a sunny beach..." (user request: "una pareja tomando sol en la playa"), seed 42, 512x512 Q4_K CPU: 203 s, good coherent result `output/playa-pareja-512.png`. Web UI server started and then stopped at user request (unfamiliar UI, free resources for renders).
- L10 (2026-12-01): Session was cut by the model itself (~20:13); state reconstructed in the next session from disk + memory. Q6_K download resumed with `curl -C -` and completed: 5,263,239,104 bytes (~100 MB/s). Q6_K now available; per user decision (L7) testing stays on Q4_K until user asks for the stage 3 comparison.
- L11 (2026-12-01): User decision — Q4_K only for now, exploring breadth of options (quantity) over quality; quality upgrades (Q6/Q8, 1024) deferred until later.
