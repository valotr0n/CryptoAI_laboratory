# Development Hardware

| Resource | Value | Evidence |
| --- | --- | --- |
| OS | Windows, build 19045 | Host OS version |
| CPU | Intel Core i7-9700K @ 3.60 GHz, 8 logical processors | Windows registry and logical processor count reported during audit |
| Host RAM | 32 GB | Owner-reported |
| Docker environment | Linux x86-64, 8 logical CPUs, about 15.55 GiB RAM visible to Docker Engine | Docker Engine audit |
| GPU | NVIDIA GeForce RTX 2060, 6144 MiB dedicated VRAM | Host `nvidia-smi` |
| NVIDIA driver | 621.14 | Host `nvidia-smi` |
| Shared GPU memory | Up to 16 GB of host RAM | Owner-reported |

## Qwen3.5 measurements

The owner's earlier test of `qwen3.5:4b` used the `llamacpp` runner, a 4096-token context, and reported `100% GPU` in Ollama. The model was reported as 3.1 GB. The current model API lists 3,324,173,934 bytes (about 3.10 GiB) and Q4_K_M quantization.

| Reading | Earlier test with model loaded | Audit snapshot with no model loaded in Ollama |
| --- | --- | --- |
| Total GPU VRAM in use | 4658 / 6144 MiB | 1084 / 6144 MiB |
| GPU temperature | 36 °C | 42.8 °C |
| GPU power | 26 W | 13.21 W |

The readings are whole-device snapshots.

After Compose migration, Ollama reported that the loaded Qwen3.5 model's full size was in VRAM at a 4096-token context. A short warm request with thinking disabled and a 24-token limit measured 47.54 tokens/s during decoding. Total request time was 38.9 seconds, with 4748 of 6144 MiB in use across the device at the end. The preceding cold request timed out after 150 seconds. These timings describe individual requests.

Use the 6144 MiB dedicated VRAM as the capacity budget. Keep the primary LLM on GPU at an initial context of 4096 tokens, one parallel request, and one loaded Ollama model. Keep Open WebUI, embeddings, forecasting, and sentiment workloads on CPU by default. Check RAM visible to Docker when adding CPU services.
