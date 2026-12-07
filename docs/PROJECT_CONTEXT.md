# Project Context

CryptoAI Laboratory is a local platform for cryptocurrency market research. It will combine local language models, retrieval-augmented generation, market data, forecasting, news sentiment, automation, and monitoring. The intended distribution is a GitHub repository with a reproducible Docker Compose setup.

The development machine runs Windows and Docker Desktop. The initial services are Ollama with `qwen3.5:4b` on GPU and Open WebUI on CPU. The model and application data already live in the Docker volumes `ollama` and `open-webui`.

The current milestone is v0.1.0. Ollama and Open WebUI run under Compose with their existing volumes. See [Progress](PROGRESS.md) for the migration and the remaining verification steps.

Strategy work is limited to research, simulation, and backtesting. Public code and documentation are written in English where practical. Development updates to the project owner are in Russian.
