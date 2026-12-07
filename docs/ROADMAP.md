# Roadmap

| Version | Scope | Status |
| --- | --- | --- |
| v0.1.0 | Docker Compose, Ollama, Qwen3.5 4B, Open WebUI | Local baseline verified. A first-time online browser setup remains to be verified for public release. |
| v0.2.0 | CPU Qwen3-Embedding, Qdrant, document ingestion and retrieval | Planned |
| v0.3.0 | CPU Kronos-small and CryptoBERT, financial data APIs | Planned |
| v0.4.0 | Grafana, Prometheus, GPU, RAM, CPU, and generation throughput monitoring | Planned |
| v0.5.0 | Exchange market-data APIs, PostgreSQL, historical quotes | Planned |
| v0.6.0 | AI agents and n8n automation | Planned |
| v0.7.0 | Freqtrade and FreqAI backtesting, quantitative research | Planned |
| v1.0.0 | Installer, reproducible deployment, final README, public release | Planned |

Record progress and verification results in [Progress](PROGRESS.md). Complete the public README and verify the full installation flow before release.

## v0.2.0 tasks

The milestone is complete when a user can index a local document, ask about it in Open WebUI, and identify the passage that supports the answer.

- [ ] Verify `qwen3-embedding:0.6b` in a separate CPU-only Ollama service. Use its own model volume and check that generating embeddings does not evict the GPU chat model.
- [ ] Add Qdrant with persistent storage on the Compose network. Measure the embedding dimension and use it to configure the collection. Verify that indexed vectors survive a restart.
- [ ] Build ingestion from `data/documents/` in `rag/ingestion/`. Start with Markdown and plain text, then add text-based PDFs. Extract and split text, keeping the file name, section or page, and a stable fragment ID.
- [ ] Add document reindexing. Reprocessing an unchanged file should avoid duplicate fragments. Updating a file should replace fragments that are no longer in the source.
- [ ] Build retrieval in `rag/retrieval/`. Embed the question, query Qdrant, and return relevant passages with source metadata. Check retrieval on its own before adding generation.
- [ ] Build a local answer endpoint in `services/analyst/`. Fit the prompt, selected passages, and room for the reply within the verified 4096-token context. Include source references in the answer and report insufficient evidence when the indexed documents do not cover the question.
- [ ] Expose the endpoint to Open WebUI as a separate document chat option. Check that the ordinary Qwen chat still works and that an answer in document chat leads back to the file and passage used.
- [ ] Run acceptance checks with a small set of documents and expected answers. Cover a matching question, a question with no supporting passage, a document update, repeat ingestion, and service restart. Record CPU, RAM, GPU VRAM, and request time for the test run.
- [ ] Pin the verified images and record the commands for startup, indexing, search, and reindexing in `docs/`. Keep working documents and model data in local storage.

Scanned PDFs, scheduled collection, and live market feeds are outside this milestone.
