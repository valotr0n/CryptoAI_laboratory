# CryptoAI Laboratory

At the start of each session, read this file and [Project Context](docs/PROJECT_CONTEXT.md), [Architecture](docs/ARCHITECTURE.md), [Roadmap](docs/ROADMAP.md), [Progress](docs/PROGRESS.md), and [Hardware](docs/HARDWARE.md). Check Git status and preserve existing changes.

- Use Docker Compose to manage CryptoAI Laboratory infrastructure.
- Explain decisions and results to the project owner in Russian. Prefer English for code and public documentation.
- Work on one milestone at a time. Check dependency compatibility and verify each component before starting the next. Record verification results in `docs/` after each stage. Complete the public README when preparing the release.
- Run the main LLM on the RTX 2060 within its 6 GiB of dedicated VRAM. Keep embeddings and additional financial models on CPU by default. Start from the tested 4096-token context, one parallel request, and one loaded Ollama model.
- Preserve the existing `ollama` and `open-webui` Docker volumes. Reuse downloaded models. Require separate approval for `docker compose down -v`, `docker volume prune`, or `docker system prune`.
- Limit Docker changes to CryptoAI Laboratory. Never modify or remove containers, volumes, networks, or other resources belonging to another project. Obtain approval before migrating the current containers or changing the running infrastructure as part of this audit.
- Keep secrets, model weights, backups, and private data out of Git. Keep security controls enabled and obtain approval before publishing changes to GitHub.
- Use market data and strategy execution for research, simulation, and backtesting. Never place real trades or enable live order execution.
- Keep services modular. Pin successfully tested images and document the runtime and version checks.
