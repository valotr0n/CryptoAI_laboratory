# Progress

## 2026-12-07 audit

| Area | Verified status |
| --- | --- |
| Git | Local branch `main` had no commits. `origin` is configured. Remote contents were outside this audit. |
| Docker | `desktop-linux` context. Client and Engine 29.10.1, Compose v5.8.1. |
| Containers | Standalone `ollama` and `open-webui` are running with `unless-stopped` restart policies and loopback port bindings. Open WebUI is healthy. Both containers lack the Compose project label. |
| Images | Ollama reports 0.40.21 and Open WebUI reports 0.13.5. The running image IDs match the local tagged images. |
| Network | Both services are attached to the `crypto-ai` bridge. Ollama also uses the default `bridge`. |
| Volumes | Both named volumes use the `local` driver, have no labels, and are mounted read-write by their respective standalone containers. |
| Ollama API | `/api/version` returned HTTP 200. `/api/tags` listed `qwen3.5:4b` and `qwen2.5:3b`. `/api/ps` showed no loaded model. |
| Open WebUI API | `/health` returned HTTP 200 with a healthy status. `/api/version` returned HTTP 200. Account, chat, and connection checks through the interface remain pending. |
| Compose | `docker compose config --quiet` passed. `docker compose ps -a` listed no services. |

At the time of the audit, the Compose file matched the active volume destinations, loopback ports, GPU request, restart policies, and key Ollama settings. It used mutable image tags (`latest` and `main`) and fixed volume names. Its short-form `depends_on` ordered startup without waiting for Ollama to be ready. The standalone containers held ports 11434 and 3000 before migration.

The local audit did not exercise inference or measure throughput. The earlier GPU test is documented in [Hardware](HARDWARE.md). Later roadmap components exist only as plans and directory scaffolding.

## 2026-12-07 migration

- Both standalone containers were stopped before backup. The two archives were checked for readability, model files, and the Open WebUI database. The archives and their SHA-256 checksums are stored locally under `data/backups/`.
- The Compose services started from the local digest references with the original named volumes. The standalone containers remain stopped for rollback.
- Both model tags are available from the host and from the Open WebUI container over the Compose network. Open WebUI passed its health check and the mounted SQLite database returned `ok` from `PRAGMA quick_check`.
- Both Compose services were restarted. Open WebUI returned to healthy status and Ollama still listed both models.
- Ollama reported the full loaded model size in VRAM at a 4096-token context.
- A cold generation request timed out after 150 seconds. A shorter request with the model already loaded generated 24 tokens at 47.54 tokens/s during decoding and took 38.9 seconds end to end. Total device VRAM at the end of the run was 4748 of 6144 MiB.
- The owner confirmed Qwen3.5 replies from both the terminal and Open WebUI. Short prompts in new browser chats had exceeded the context limit. Disabling **Builtin Tools** for `qwen3.5:4b` in Open WebUI resolved the error with the server context at 4096 tokens. The owner confirmed there were no pre-migration chats.
- The base Compose file pins the verified images by digest. Their registry manifests resolved for Linux amd64 and arm64. The migration override inherits the pins and retains the local-only pull policy and existing volumes.

## 2026-12-07 fresh-install check

- The pinned images started in a separate Compose project with new Ollama and Open WebUI volumes and separate loopback ports. Open WebUI passed its health check and Ollama initially listed zero models.
- Only Qwen3.5 was copied from the local Ollama backup into the test volume. Open WebUI saw the model after creation of its first local account through the API. The test used pre-existing Docker images and put Open WebUI in offline mode to avoid model downloads.
- An authenticated request through the test Open WebUI API received a Qwen3.5 answer about market candlesticks. Ollama reported the full loaded model size in VRAM at a 4096-token context.
- The test containers and network were removed. The test volumes remain. The development stack passed its health check and retained both model tags. Browser interaction on the clean installation and downloading the model from its registry were outside the completed check.

## Compose migration plan

The base Compose file assigns volumes to the Compose project for fresh installations. For this machine, use [the migration override](../config/compose.migration.yaml) to reuse the existing volumes and the images already present in Docker.

```powershell
docker compose -f compose.yaml -f config/compose.migration.yaml config --quiet
```

- [x] Audit the running standalone services and validate the base and migration configurations.
- [x] Agree on a maintenance window, stop the standalone containers, and verify both backups.
- [x] Start the Compose services, verify volume and model continuity, and measure GPU inference.
- [x] Verify manual Qwen3.5 chat from the terminal and Open WebUI.
- [x] Pin the verified release images.
- [x] Validate startup with fresh volumes and a first response through Open WebUI using a local model copy.
- [ ] Before public release, verify first-run browser steps and model download on a separate online installation, then finalize the README.

Execute only after the owner approves a maintenance window. Keep the existing volumes and retain the stopped standalone containers for rollback.

1. **Prepare the migration configuration.** Declare both existing volumes with `external: true` and their exact names, so Compose requires the volumes to exist and treats their lifecycle as external. Use the same images that back the running containers. Keep loopback bindings, GPU access only for Ollama, and the current Ollama settings. Let Compose create the project network and resolve `ollama` by service name. Compare the effective container settings with the proposed configuration, including runtime overrides and data outside the named volumes. Validate with `docker compose config --quiet`. [Docker volume reference](https://docs.docker.com/reference/compose-file/volumes/) · [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
2. **Stop and back up.** Stop standalone `open-webui`, then `ollama`. Archive both named volumes with read-only mounts to a local directory such as `data/backups/`, using an already available helper image. Check archive readability, expected entries, and checksums before proceeding. If the backup fails, restart the original containers in dependency order and investigate before retrying.
3. **Start the Compose services.** Run `docker compose -f compose.yaml -f config/compose.migration.yaml up -d --pull never` after the old containers release the ports. Compose generates different container names, which allows the original containers to remain available for rollback. Confirm project labels, actual mounted volume names and targets, port bindings, and GPU allocation. Use both configuration files for subsequent Compose operations on this installation. [Docker Compose up reference](https://docs.docker.com/reference/cli/docker/compose/up/)
4. **Verify service and data continuity.** Check both HTTP endpoints and compare the model inventory with the baseline. Generate a short response with the existing `qwen3.5:4b` at a 4096-token context. Check GPU offloading with `ollama ps` while the model remains loaded, capture VRAM with `nvidia-smi`, and record tokens per second from Ollama completion stats. Verify Open WebUI health, access to the existing account and available chats or settings, and chat completion through the UI. Restart the Compose services once and recheck persistence.
5. **Roll back if verification fails.** Run `docker compose -f compose.yaml -f config/compose.migration.yaml stop` to release both ports. Confirm that no Compose service is still using the volumes, then restart standalone `ollama` and `open-webui` in that order. If a data issue requires restoration, preserve the current volumes and coordinate restoring the backups to separate volumes before redirecting services.
6. **Verify the local baseline.** Pin the verified images and record the results of an isolated installation with separate resources and storage. Handle any removal of retained standalone containers as a separate approved action. The full online installation check and final README are tracked as release work.

### Pinned images

These digests are used by the running containers and are pinned in the base Compose file.

| Service | API version | Digest reference |
| --- | --- | --- |
| Ollama | 0.40.21 | `ollama/ollama@sha256:8079c3b9ed3c128e1eb2f5f59157f5ad895b7050eb8a9fcd4c06f496b282c3fd` |
| Open WebUI | 0.13.5 | `ghcr.io/open-webui/open-webui@sha256:ff7f7cbb4545aacec2c22d085b2bc406b299c119bd98747421124a1a6c03795f` |
