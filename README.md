
# CryptoAI Laboratory

A self-hosted AI-powered cryptocurrency research
laboratory built with Docker.

The project combines local language models,
financial forecasting, sentiment analysis,
RAG, and system monitoring.

## Project Status

v0.1.0 is in progress. Ollama and Open WebUI are running as standalone containers. The Compose configuration passes validation. Migration and end-to-end verification are pending.

## Technology Stack

| Component | Purpose | Status |
|---|---|---|
| Docker | Infrastructure | Engine and Compose verified locally |
| Ollama | Local AI inference | Running standalone |
| Qwen3.5 4B | AI analyst | Present locally and previously tested on GPU |
| Open WebUI | Chat interface | Running standalone and healthy |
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

Installation instructions will be verified during v0.1.0. For an existing Docker setup with these volumes, see the [migration plan](docs/PROGRESS.md#compose-migration-plan) before starting Compose. The current Compose services use loopback ports 11434 for Ollama and 3000 for Open WebUI.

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
