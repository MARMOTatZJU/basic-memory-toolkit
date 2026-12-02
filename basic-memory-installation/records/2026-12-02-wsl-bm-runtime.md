# Basic Memory in Ubuntu-24.04 WSL2, 2 December 2026

## Deployment

The requested installation-mode runtime uses the toolkit's [Dockerfile](../docker/basic-memory.dockerfile), [version pins](../config/versions.env), and [Compose file](../docker/compose.yaml). It runs the local Basic Memory 1.0.0 MCP server and an internal Ollama 0.40.15 embedding service. The project is `main`. The published Streamable HTTP endpoint is `http://127.0.0.1:8000/mcp`.

The December host uses Docker Engine 29.9.3 and containerd 2.4.2. This installation added Buildx 0.38.1, Compose 5.7.0 and NVIDIA Container Toolkit 1.20.1 using the database's host installers. A container saw the GeForce GTX 1660 Ti Max-Q, 6144 MiB and Windows driver 621.47. The application and embedding service each have the Compose restart policy `unless-stopped`.

| Artifact | Location or identity |
| --- | --- |
| User-owned Markdown notes on WSL | `~/.local/share/bm-toolkit/notes`, mounted at `/notes` |
| Project settings and SQLite indexes | Docker volume `basic-memory-installation_basic-memory-state` |
| Installed embedding model | Docker volume `basic-memory-installation_ollama-models` |
| Runtime configuration on this host | `config/runtime.env` in this bundle |
| Build context, checked-out release, dependency inventories, and build logs | `~/.local/share/bm-toolkit/build-1.0.0` |
| Verified Nomic download, manifests and transfer receipt | `~/.local/share/bm-toolkit/model-nomic-v1.5` |
| Built application image | `local/basic-memory-complete:1.0.0`, manifest `sha256:3f3e91bc9198ce81300b8163f934997903b1b6542cbb935b2179271d79255062` |
| Ollama image | `ollama/ollama@sha256:a717bfc1c56acfc2e85d3109bd40a7646258ec9062c40cea83b9ed0927eb4223` |

## Build and model import

The source tag `v1.0.0` resolved to `c9bd187b83baba549d5cd16bacc180f8023d51c8`. Its lock and project metadata matched the database copies byte for byte. The host build used the pinned Ubuntu base, uv 0.13.7, managed CPython 3.13.18 and SQLite 3.53.1. The Python, build-backend and complete application targets were built in sequence. The only changed build pin was Ubuntu's CA certificate package, `20261130ubuntu0.24.04.1`, available in the signed repository. The backend and application preparation helpers verified the locked archives. The final build installed all five extras and checked 192 installed distributions.

To repeat the final image build from this host's retained context, run in WSL Bash:

```bash
cd ~/.local/share/bm-toolkit/build-1.0.0
sudo docker buildx build --provenance=false --build-arg BM_CA_CERTIFICATES_VERSION=20261130ubuntu0.24.04.1 --target basic-memory -t local/basic-memory-complete:1.0.0 --load .
```

Ollama's direct registry pull rejected a redirect because DNS returned a non-public address. The [toolkit model downloader](../scripts/fetch-embedding-model.py) fetched the pinned manifest and four blobs over HTTPS on WSL and verified their SHA-256 digests. A temporary Ubuntu container copied the verified store into the stopped Ollama service's volume. The restarted service reported model ID `0a109f422b47`. Its on-volume manifest matched `sha256:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f`.

## Daily commands

In WSL Bash, start from the installation bundle. These commands use the deployment's project name and runtime settings. The start command reuses local images and the verified model volume.

```bash
cd ~/Projects/AICodingWorkspace/basic-memory-toolkit/basic-memory-installation
sudo bash -c 'source scripts/common.sh; bm_load_runtime; bm_compose ps'
sudo bash -c 'source scripts/common.sh; bm_load_runtime; bm_compose stop'
sudo bash -c 'source scripts/common.sh; bm_load_runtime; bm_compose up -d --pull never --wait'
```

## Acceptance on this host

The [runtime verifier](../scripts/verify.sh) passed for Basic Memory 1.0.0, Python dependency consistency, SQLite FTS5 and sqlite-vec, and 768-dimensional Nomic embeddings. Ollama reported 100% GPU placement and 335 MB for the loaded model. Its runner loaded CUDA 13 on this host. The [host verification log](../validation/runtime-wsl-20261202/verify.log) contains the output.

A client in WSL negotiated MCP protocol 2025-06-18 at the published endpoint and discovered 12 tools. On the first GPU cold start, a write timed out after creating the disposable Markdown file. The client read the file, submitted an update, received acknowledgment, and read back the change. Text, semantic and hybrid queries each retrieved the expected note. A direct edit to the WSL bind mount appeared in text search through the file watcher. After both services restarted, a fresh MCP session read the note and repeated all three searches. MCP deletion removed the test note from the host. Both services reported healthy at handoff.

The bundle validator has two known checkout-level issues. Six earlier Markdown links point to absent historical workspace assets. Six reference files match the recorded digests when serialized with CRLF line endings. The installed application's lock and metadata matched the pinned source without conversion. Backup restoration and client-specific MCP configuration were outside this deployment test.
