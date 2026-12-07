# Architecture

## Baseline

| Service | Host endpoint | Persistent storage | Compute |
| --- | --- | --- | --- |
| Ollama with Qwen3.5 4B | `127.0.0.1:11434` | `ollama` → `/root/.ollama` | NVIDIA GPU |
| Open WebUI | `127.0.0.1:3000` | `open-webui` → `/app/backend/data` | CPU |

Open WebUI uses `http://ollama:11434` inside Docker. The standalone containers share the `crypto-ai` bridge. The draft Compose project, named `crypto-ai-laboratory`, defines the same host ports and service URL and will provide its own default bridge and service DNS. Ollama is the only service with a GPU device request.

## Planned components

| Component | Role | Compute |
| --- | --- | --- |
| Qwen3-Embedding 0.6B and Qdrant | Document embeddings and vector retrieval | CPU |
| Kronos-small and CryptoBERT | Candle forecasting and market sentiment | CPU |
| FastAPI and PostgreSQL | Service APIs and historical market data | CPU |
| Prometheus, exporters, and Grafana | Runtime metrics and dashboards | CPU |
| n8n | Research workflow automation | CPU |
| Freqtrade and FreqAI | Simulated strategy research and backtesting | CPU |

The analyst will use Ollama for reasoning over inputs from retrieval, market data, forecasting, and sentiment services as those modules become available.

## Repository layout

| Path | Purpose |
| --- | --- |
| `config/`, `prompts/` | Configuration and model system prompts |
| `docs/` | Project context, design, roadmap, hardware, and progress |
| `services/forecasting/`, `services/sentiment/`, `services/embeddings/` | Forecasting, sentiment, and vectorization services |
| `services/market-data/`, `services/analyst/` | Market collection and analyst orchestration |
| `rag/ingestion/`, `rag/retrieval/` | Document processing and knowledge retrieval |
| `monitoring/grafana/`, `monitoring/prometheus/`, `monitoring/exporters/` | Dashboards, provisioning, metrics, and exporters |
| `workflows/` | n8n workflow definitions |
| `research/notebooks/`, `research/backtesting/` | Research and simulated strategy evaluation |
| `scripts/`, `tests/`, `.github/workflows/` | Installation and maintenance, tests, and CI/CD |
| `data/` | Local datasets, documents, reports, and backups, ignored by Git |

The module directories are scaffolding. Git tracks files, so empty directories will appear in a clone when their first files are committed.
