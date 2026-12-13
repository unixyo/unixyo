### Hi, I'm unixyo

I make AI models run faster on one AMD Radeon RX 6900 XT, a consumer RDNA2 card (`gfx1030`) that is not on AMD's ROCm support list for Linux: GPU kernels written directly in HIP C++, and the patches that put them into PyTorch, the Strata inference engine, music source separation and voice-model training. One machine: RX 6900 XT 16 GB, Ryzen 7 7800X3D, 64 GB RAM, Linux.

#### Measured results

Each row links its full report, including what did not work.

| Workload | Result | Compared with | Report |
|---|---|---|---|
| **LLM:** a `Q6_K` GGUF of a Qwen4-35B-A3B derivative (not the official Qwen weights) in Strata | 2,106 tok/s reading a 4K prompt; 104 tok/s writing chat replies (median of three) | 1,642 and 73.4 tok/s: an earlier build of my Strata branch (commit not recorded) that already ran an unpublished DFlash2 drafter and the earlier patches' kernels, including `dense_i8`, Vop3p's Strata integration of my int8 GEMM ([#7519](https://github.com/Niko1221/Strata/pull/7519)). A before/after of my own configuration, not of kernels alone; one run each; stock Strata not measured; both runs used two W8A8 prompt paths whose end-to-end quality was not measured. | [results](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/blob/main/results/qwen4-35b-a3b-384k-q6k-rdna2.md) · [upstream report](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k) (raw files for five of nine runs) |
| **Music source separation:** `solovoice_pope` (a PoPE model), one 3 min 46 s song | 14.9 s full-song demix, warmed up, mean of two; 70.6 dB SNR against an unpatched FP16 reference | 62.3 s with chunked PyTorch SDPA (AMP, unfused PoPE, mean of two; 4.2×), or 41.9 s with PoPE-pytorch's Triton path (2.8×). Both baselines are from an earlier run. | [seplab-rdna2-direct-hip](https://github.com/unixyo/seplab-rdna2-direct-hip) |
| **Video VAE decode:** Qwen-Image VAE (Wan 2.1 architecture; the report's "Wan 2.1" row), 81 frames at 640×640 from a synthetic latent | 15.4 s, 1.5 GiB PyTorch peak allocated GPU memory; 82.6 dB PSNR against the FP32 decoder | 38.3 s, 7.0 GiB with ComfyUI's WanVAE, unpatched, FP16 (2.5×). The accelerated arm tiles the decode and the baseline does not (ComfyUI's own tiled decode was not compared); both arms ran with two MIOpen solvers off per the install guide (not default MIOpen), one timed decode per arm, on a pre-`v0.4.0` build with pre-release PyTorch 2.12 / ROCm 10.2 (HIP 7.17). | [torch-rdna2 v0.4 report](https://github.com/unixyo/torch-rdna2/blob/main/REPORT_TORCH_RDNA2_V04_VAE.md) (per-run records not public) |

#### Taken up by others

- **Strata upstream:** the maintainer committed my RX 6900 XT benchmark report ([`559c5cb`](https://github.com/Niko1221/Strata/commit/559c5cb9524257aa52a1c284f9cd3f6870465075); it lists `dense_i8` under my patch `0002` without naming Vop3p, whose integration it is) and my fix to the `fused_gr` Q8_0 kernels with me as author ([`f533df61`](https://github.com/Niko1221/Strata/commit/f533df61e03ddfd8787617d705f6c56cf6d4f539), in tag v0.2.29).
- **My INT8 kernel in Strata's prompt path** ([issue #1](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/1)): Vop3p built the integration, with a normalized block Walsh–Hadamard rotation of their own; they name my `convrot256` as the idea for it. `convrot256` is my HIP version of the ConvRot method, which is not mine. Their test on a dual RX 6900 XT machine with Qwen3.8-Flash-Next `IQ3_S`, rotated W8A8 against FP16, two interleaved pairs: prompt reading +7.3% at 4K to +18.0% at 128K. Their upstream PR [#7519](https://github.com/Niko1221/Strata/pull/7519) is open.
- **My Qwen4 patches on an RX 6800** ([issue #3](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/3)): a user applied all seven and passed the ten parity checks. Against their fork's plain #7774 port, on a `UD-IQ4_XS` pack without DFlash2 or a quality benchmark: chat decode +8.9%, agent decode +10.1%, prompt reading −1.3% to −1.4%. They state that my headline numbers were "not reproduced here".
- **Merged fix:** [Music-Source-Separation-Training#278](https://github.com/ZFTurbo/Music-Source-Separation-Training/pull/278), a ROCm training crash in BS-Roformer attention.

#### How the numbers are made

By default a change passes when a person sees or hears no difference side by side at the same seed; bit-exact or tolerance checks are recorded alongside, and are required where bytes must match. AI models did most of the experiments and the kernel search and implementation: mostly GPT Pro, with Gemini writing first kernel implementations and Claude doing early reproduction checks and documentation. I set the direction, ran the machine and made the listening and viewing judgements; every measurement ran on my own machine.

#### Where to start

[Set up an RDNA2 card with your coding agent](https://github.com/unixyo/rdna2-gfx1030-ai-handbook/blob/main/AGENTS.md) · LLMs: [strata-rdna2-gfx1030-recipe](https://github.com/unixyo/strata-rdna2-gfx1030-recipe) · PyTorch kernels: [torch-rdna2](https://github.com/unixyo/torch-rdna2) · Images: [imagegen-recipes](https://github.com/unixyo/rdna2-gfx1030-imagegen-recipes) (ComfyUI), [diffusion kernels](https://github.com/unixyo/rdna2-diffusion-sage-hip) · Audio: [seplab](https://github.com/unixyo/seplab-rdna2-direct-hip), [applio](https://github.com/unixyo/applio-rdna2-direct-hip) · Operator-level measurements, including failures: [handbook](https://github.com/unixyo/rdna2-gfx1030-ai-handbook)
