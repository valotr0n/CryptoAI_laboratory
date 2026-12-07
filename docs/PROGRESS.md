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

The Compose file matches the active volume destinations, loopback ports, GPU request, restart policies, and key Ollama settings. It uses mutable image tags (`latest` and `main`) and fixed volume names managed by Compose by default. It also uses short-form `depends_on`, which orders startup without waiting for Ollama to be ready. Starting the draft while the standalone containers hold ports 11434 and 3000 would cause port conflicts.

The local audit did not exercise inference or measure throughput. The earlier GPU test is documented in [Hardware](HARDWARE.md). Later roadmap components exist only as plans and directory scaffolding.

## Compose migration plan

The base Compose file assigns volumes to the Compose project for fresh installations. For this machine, use [the migration override](../config/compose.migration.yaml) to reuse the existing volumes and the images already present in Docker.

```powershell
docker compose -f compose.yaml -f config/compose.migration.yaml config --quiet
```

- [x] Audit the running standalone services and validate the base and migration configurations.
- [ ] Agree on a maintenance window, stop the standalone containers, and verify both backups.
- [ ] Start the Compose services, verify volume and model continuity, and measure GPU inference.
- [ ] Walk through manual model testing and check the existing Open WebUI account and chat history.
- [ ] Pin the verified release images and validate a fresh installation.

Execute only after the owner approves a maintenance window. Keep the existing volumes and retain the stopped standalone containers for rollback.

1. **Prepare the migration configuration.** Declare both existing volumes with `external: true` and their exact names, so Compose requires the volumes to exist and treats their lifecycle as external. Use the same images that back the running containers. Keep loopback bindings, GPU access only for Ollama, and the current Ollama settings. Let Compose create the project network and resolve `ollama` by service name. Compare the effective container settings with the proposed configuration, including runtime overrides and data outside the named volumes. Validate with `docker compose config --quiet`. [Docker volume reference](https://docs.docker.com/reference/compose-file/volumes/) · [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
2. **Stop and back up.** Stop standalone `open-webui`, then `ollama`. Archive both named volumes with read-only mounts to a local directory such as `data/backups/`, using an already available helper image. Check archive readability, expected entries, and checksums before proceeding. If the backup fails, restart the original containers in dependency order and investigate before retrying.
3. **Start the Compose services.** Run `docker compose -f compose.yaml -f config/compose.migration.yaml up -d --pull never` after the old containers release the ports. Compose generates different container names, which allows the original containers to remain available for rollback. Confirm project labels, actual mounted volume names and targets, port bindings, and GPU allocation. Use both configuration files for subsequent Compose operations on this installation. [Docker Compose up reference](https://docs.docker.com/reference/cli/docker/compose/up/)
4. **Verify service and data continuity.** Check both HTTP endpoints and compare the model inventory with the baseline. Generate a short response with the existing `qwen3.5:4b` at a 4096-token context. Check GPU offloading with `ollama ps` while the model remains loaded, capture VRAM with `nvidia-smi`, and record tokens per second from Ollama completion stats. Verify Open WebUI health, access to the existing account and available chats or settings, and chat completion through the UI. Restart the Compose services once and recheck persistence.
5. **Roll back if verification fails.** Run `docker compose -f compose.yaml -f config/compose.migration.yaml stop` to release both ports. Confirm that no Compose service is still using the volumes, then restart standalone `ollama` and `open-webui` in that order. If a data issue requires restoration, preserve the current volumes and coordinate restoring the backups to separate volumes before redirecting services.
6. **Close v0.1.0.** Pin the verified images in the release configuration and update this log and the installation instructions. Verify the fresh-install path separately from migration using separate project resources and storage. Handle any removal of retained standalone containers as a separate approved action.

### Local image references for migration

These references resolved locally to the image IDs of the running containers during the audit. They are candidates for the Compose verification.

| Service | API version | Local digest reference |
| --- | --- | --- |
| Ollama | 0.40.21 | `ollama/ollama@sha256:8079c3b9ed3c128e1eb2f5f59157f5ad895b7050eb8a9fcd4c06f496b282c3fd` |
| Open WebUI | 0.13.5 | `ghcr.io/open-webui/open-webui@sha256:ff7f7cbb4545aacec2c22d085b2bc406b299c119bd98747421124a1a6c03795f` |
