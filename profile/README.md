# MAJOR//MINOR

Independent research into models, agents, inference, compression, and applied AI systems.

[Research and publications](https://majorminor.xyz)

## Build with local AI

| Project | Description |
|---|---|
| [Hermes Voice](https://github.com/majorminorlabs/hermes-voice) | Talk to a Hermes Agent profile through Home Assistant Assist. |
| [cairn](https://github.com/majorminorlabs/cairn-os) | Customize a Debian system by asking Hermes Agent. Developer preview. |
| [Talaria](https://github.com/majorminorlabs/tools-talaria) | Connect to a self-hosted Hermes Agent from your iPhone. |

## Run models on your hardware

Start with the [VRAM tier map](https://github.com/majorminorlabs/vram-tier-map) to see what fits your GPU.

- NVIDIA: [CUDA recipes](https://github.com/majorminorlabs/cuda-recipes)
- AMD: [ROCm recipes](https://github.com/majorminorlabs/rocm-recipes)

## Compare models and agents

[Model comparisons hub](https://github.com/majorminorlabs/research-model-comparisons)

### How much does model size matter for agents?

- [4B agent models](https://github.com/majorminorlabs/research-4b-agent-models)
- [7B and 8B agent scaling](https://github.com/majorminorlabs/research-7b-8b-agent-scaling)

### How do models and agents compare on the same task?

- [Luna 5.6 vs. 6](https://github.com/majorminorlabs/research-luna-5.6-vs-6)
- [Four Claude models building a Tron runner](https://github.com/majorminorlabs/research-claude-tron-runner-comparison) · [Release v1.0.0](https://github.com/majorminorlabs/research-claude-tron-runner-comparison/releases/tag/v1.0.0)
- [Devin agent benchmark](https://github.com/majorminorlabs/research-devin-agent-benchmark) · [Release v5.0.0](https://github.com/majorminorlabs/research-devin-agent-benchmark/releases/tag/v5.0.0)

### How well can models classify evidence?

- [Evidence classifier](https://github.com/majorminorlabs/research-evidence-classifier)

### What changes with quantization and inference optimizations?

- [Qwen3 8B quantization](https://github.com/majorminorlabs/research-qwen3-8b-quantization)
- [Qwen4 inference speed on an RTX 3070](https://github.com/majorminorlabs/research-qwen4-3070-speedup) · [Release v1.0.0](https://github.com/majorminorlabs/research-qwen4-3070-speedup/releases/tag/v1.0.0)

## Research graphics

[Experiment plates](https://github.com/majorminorlabs/tools-experiment-plates)

[Repository conventions](../README.md)

## Selected releases

- [Qwen4 RTX 3070 study v1.0.0](https://github.com/majorminorlabs/research-qwen4-3070-speedup/releases/tag/v1.0.0) — sanitized inference-speed evidence, graphics and a reproducible median correction.

- [Four Claude models, one runner prompt](https://github.com/majorminorlabs/research-claude-tron-runner-comparison/releases/tag/v1.0.0) — source, comparison tooling, and a bounded one-shot interpretation.
- [Devin benchmark v5.0.0](https://github.com/majorminorlabs/research-devin-agent-benchmark/releases/tag/v5.0.0) — published paired evaluation and replication evidence.
- [E028 evidence-classifier release](https://github.com/majorminorlabs/research-evidence-classifier) — code, aggregate metrics, sanitized manifests, and publication audits.
