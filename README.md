
# CryptoAI Laboratory

A self-hosted AI-powered cryptocurrency research
laboratory built with Docker.

The project combines local language models,
financial forecasting, sentiment analysis,
RAG, and system monitoring.

## Project Status

v0.1.0 is in progress. Ollama 0.40.21 and Open WebUI 0.13.5 run under Compose and their images are pinned by digest. Qwen3.5 has been tested from the terminal and the browser on the development installation. An isolated setup with new volumes also returned a GPU-generated response through the Open WebUI API using a local copy of the model.

## Technology Stack

| Component | Purpose | Status |
|---|---|---|
| Docker | Infrastructure | Engine and Compose verified locally |
| Ollama | Local AI inference | Running under Compose |
| Qwen3.5 4B | AI analyst | Present locally and previously tested on GPU |
| Open WebUI | Chat interface | Running under Compose and healthy |
| Qwen3-Embedding | RAG embeddings | Planned |
| Kronos-small | Market forecasting | Planned |
| CryptoBERT | Sentiment analysis | Planned |
| Qdrant | Vector database | Planned |
| PostgreSQL | Market data | Planned |
| Grafana | Monitoring dashboards | Planned |
| Prometheus | Metrics collection | Planned |
| n8n | Automation | Planned |

## Development Hardware

- GPU: NVIDIA GeForce RTX 2060 (6 GB VRAM)
- RAM: 32 GB
- OS: Windows
- Runtime: Docker Desktop with Linux containers

Qwen3.5 4B has been successfully tested
with 100% GPU offloading and a 4096-token context.

## Project Goals

- Local AI-powered cryptocurrency research
- Market forecasting and sentiment analysis
- Retrieval-augmented generation (RAG)
- Real-time infrastructure monitoring
- Reproducible deployment with Docker Compose
- No mandatory paid AI subscriptions

## Installation

### Fresh installation

Use Docker Desktop with Linux containers, Docker Compose, and NVIDIA GPU access enabled. From the repository directory, run:

```powershell
docker compose config --quiet
docker compose up -d --wait
docker compose exec ollama ollama pull qwen3.5:4b
```

The first setup downloads the images and model if they are missing. Later starts reuse Docker storage. Open [Open WebUI](http://127.0.0.1:3000), create the first local account, select `qwen3.5:4b`, and try `Explain what a market candlestick shows in one sentence.` Ollama is available on `127.0.0.1:11434`.

If a short prompt in a new Open WebUI chat exceeds the 4096-token context, open **Admin Panel → Settings → Models**, edit `qwen3.5:4b`, and turn off **Builtin Tools** under **Features**. Save and try the same prompt in a new chat. This resolved the error on the development machine.

### Existing installation with standalone containers

If Ollama and Open WebUI already use the `ollama` and `open-webui` volumes, follow the [migration plan](docs/PROGRESS.md#compose-migration-plan) to reuse their data.

### Try the model after migration

Open [Open WebUI](http://127.0.0.1:3000), sign in, and select `qwen3.5:4b`. To chat with the model from a terminal, run:

```powershell
docker compose -f compose.yaml -f config/compose.migration.yaml exec ollama ollama run qwen3.5:4b
```

In another terminal, check GPU offloading and context length while the model is loaded:

```powershell
docker compose -f compose.yaml -f config/compose.migration.yaml exec ollama ollama ps
nvidia-smi
```

## Documentation

- [Project context](docs/PROJECT_CONTEXT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Progress and migration plan](docs/PROGRESS.md)
- [Hardware and GPU measurements](docs/HARDWARE.md)

## Disclaimer

This project is intended for educational and
research purposes. AI-generated forecasts
do not guarantee trading profitability.
