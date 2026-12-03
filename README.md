# Local AI

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Ollama](https://img.shields.io/badge/Ollama-ROCm-black)](https://ollama.com/)
[![Open WebUI](https://img.shields.io/badge/Open%20WebUI-chat%20UI-4B5563)](https://openwebui.com/)
[![SearXNG](https://img.shields.io/badge/SearXNG-metasearch-3050FF)](https://docs.searxng.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**English** · [Deutsch](#deutsch)

**Plais** – private local AI stack: **Ollama** (ROCm) + **Open WebUI** +
**SearXNG**, fully Dockerized. Model inference and chat history stay on your
machine – no cloud LLM, no API keys.

> Model downloads and web search still need internet access. Only inference
> and your data stay local.

![Open WebUI running locally](screenshots/open-webui.webp)

## Stack

| Service | Image | Local address | Role |
| --- | --- | --- | --- |
| `ollama` | `ollama/ollama:0.40.18-rocm` | `127.0.0.1:11434` | Local inference (AMD ROCm) |
| `open-webui` | `ghcr.io/open-webui/open-webui:main` | `127.0.0.1:3000` | Chat UI, RAG, model management |
| `searxng` | `searxng/searxng:latest` | `127.0.0.1:8080` | Self-hosted metasearch for web search |

All ports are published on loopback only.

## Requirements

- Linux with Docker Engine and Docker Compose v2
- AMD GPU supported by ROCm – tested with a **Radeon RX 9060 XT 16 GB**
  (`gfx1200`) on **Fedora 44**, Ollama 0.40.18 / ROCm 7.2
- ~16 GB VRAM for 12B–20B models; CPU-only works if you remove the
  `devices`/`group_add` entries, but is slow
- Disk space for models (kept in `./models`)

NVIDIA GPUs are not covered by this setup. Use the regular `ollama/ollama`
image with the NVIDIA Container Toolkit and remove the ROCm device entries.

## Quick start

```bash
git clone https://github.com/JeromeTDev/local-ai.git
cd local-ai
cp .env.example .env
sed -i "s/change-me/$(openssl rand -hex 32)/" .env
mkdir -p models open-webui
docker compose up -d
```

Open <http://localhost:3000> and register the first account – it becomes the
admin.

Pull models:

```bash
docker compose exec ollama ollama pull gemma4:12b
docker compose exec ollama ollama pull nomic-embed-text
```

Then in Open WebUI:

1. **Admin → Settings → Connections → Ollama**: `http://ollama:11434`
   (preconfigured via `OLLAMA_BASE_URL`; the value is stored in the database on
   first start and wins afterwards).
2. **Admin → Settings → Web Search**: engine `searxng`, URL
   `http://searxng:8080/search?q=<query>`.
3. **Documents → Embedding**: `nomic-embed-text` for RAG.

## Configuration

Settings live in [`docker-compose.yml`](docker-compose.yml):

| Variable | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_CONTEXT_LENGTH` | `16384` | Context window |
| `OLLAMA_NUM_PARALLEL` | `1` | Parallel requests (VRAM usage) |
| `OLLAMA_KEEP_ALIVE` | `30m` | Keep the model loaded |
| `OLLAMA_HOST` | `0.0.0.0:11434` | Listen address inside the container |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Max models kept in VRAM |
| `OLLAMA_NO_CLOUD` | `1` | Disable Ollama cloud features |
| `OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama URL for Open WebUI |
| `ENABLE_PERSISTENT_CONFIG` | `true` | Store settings in the database |
| `ENABLE_MEMORIES` | `true` | Enable Open WebUI memories |
| `ENABLE_WEB_SEARCH` | `true` | Enable web search |
| `WEB_SEARCH_ENGINE` | `searxng` | Search engine |
| `WEB_SEARCH_RESULT_COUNT` | `10` | Results per search |
| `ENABLE_OPENAI_API` | `false` | Disable the OpenAI-compatible API |
| `SEARXNG_SECRET` | from `.env` | SearXNG session secret |

All services use `restart: unless-stopped`, so the stack comes back after a
reboot.

## Models for 16 GB VRAM

| Model | Size | Use |
| --- | --- | --- |
| `qwen3:8b` | ~5 GB | quick smoke test |
| `gemma4:12b` | ~8 GB | **recommended** all-rounder |
| `gpt-oss:20b` | ~12 GB | reasoning |
| `nomic-embed-text` | ~0.3 GB | embeddings for RAG |

`gemma4:12b` is the recommended default: ~8 GB, supports tools, vision and
audio.

## GPU / ROCm

The compose file passes through `/dev/kfd` and `/dev/dri` and adds the host's
`video`/`render` GIDs. The defaults (`39`/`105`) match Fedora; check yours with:

```bash
getent group video render
```

Set `VIDEO_GID` and `RENDER_GID` in `.env` if they differ.

Verify GPU offload:

```bash
docker compose logs ollama | grep 'inference compute'
# library=ROCm compute=gfx1200 ... total="15.9 GiB"

docker compose exec ollama ollama ps
# PROCESSOR should read 100% GPU
```

`HSA_OVERRIDE_GFX_VERSION` is **not** needed for `gfx1200` with ROCm 7.2. Only
set it if your GPU is not detected, e.g. `HSA_OVERRIDE_GFX_VERSION=12.0.0`.

The Ollama image is pinned. To update, change the tag in
[`docker-compose.yml`](docker-compose.yml) and run `docker compose pull ollama`.

## Data & backups

Bind mounts keep all state in the project directory:

| Path | Contents |
| --- | --- |
| `models/` | Ollama models (blobs + manifests) |
| `open-webui/` | `webui.db` (chats, users, settings), uploads, vector DB, cache |
| `.env` | SearXNG secret and optional GPU GIDs |

`models/`, `open-webui/` and `.env` are git-ignored. Back up the chat database
with the container stopped:

```bash
docker compose stop open-webui
tar czf ~/open-webui-$(date +%F).tgz \
  -C . --exclude=open-webui/cache open-webui
docker compose start open-webui
```

The containers run as root, so files created in the bind mounts are owned by
`root` on the host. Fix with `sudo chown -R "$USER:$USER" models open-webui`
if needed.

## Security

- All services bind to `127.0.0.1`; nothing is exposed to the LAN by default.
- Open WebUI authentication is enabled; the first registered user is admin.
- Keep `.env` private; it is git-ignored.
- For remote access, use a reverse proxy with TLS or a private overlay network
  such as Tailscale. Do not expose the ports directly.

## Troubleshooting

**GPU is not used**

```bash
docker compose logs ollama | grep 'inference compute'
```

Expected: `library=ROCm compute=gfx1200 ... total="15.9 GiB"`. If the GPU is
missing, check that `/dev/kfd` and `/dev/dri` are passed through and that
`VIDEO_GID`/`RENDER_GID` match `getent group video render`.

**Open WebUI cannot reach Ollama**

```bash
docker exec open-webui curl -s http://ollama:11434/api/tags
```

Both containers must be in the same Compose network (`docker compose ps`).
`OLLAMA_BASE_URL` only applies on the first start; afterwards the URL stored in
the database wins (**Admin → Settings → Connections → Ollama**). The same
applies to the embedding URL under **Documents** (`rag.ollama.base_url`).

**SearXNG returns no JSON**

`search.formats` in [`searxng/settings.yml`](searxng/settings.yml) must contain
`json`. After changing it, run `docker compose restart searxng`.

**Port already in use**

A native Ollama or another service may be listening on `11434`, `3000` or
`8080`:

```bash
ss -tlnp | grep -E '11434|3000|8080'
```

Stop the conflicting service or change the host port mapping.

**Permission errors on `models/` or `open-webui/`**

See [Data & backups](#data--backups) – the containers write as root.

## Update

```bash
docker compose pull
docker compose up -d
```

`open-webui:main` is a rolling tag. Pin a version tag for reproducible
deployments.

## License

MIT – see [LICENSE](LICENSE).

---

# Deutsch

**Plais** – privater Local-AI-Stack: **Ollama** (ROCm) + **Open WebUI** +
**SearXNG**, vollständig dockerisiert. Modell-Inferenz und Chatverlauf bleiben
auf deinem Rechner – keine Cloud-LLMs, keine API-Keys.

> Modell-Downloads und Websuche benötigen weiterhin Internetzugang. Nur
> Inferenz und deine Daten bleiben lokal.

## Stack

| Dienst | Image | Lokale Adresse | Aufgabe |
| --- | --- | --- | --- |
| `ollama` | `ollama/ollama:0.40.18-rocm` | `127.0.0.1:11434` | Lokale Inferenz (AMD ROCm) |
| `open-webui` | `ghcr.io/open-webui/open-webui:main` | `127.0.0.1:3000` | Chat-UI, RAG, Modellverwaltung |
| `searxng` | `searxng/searxng:latest` | `127.0.0.1:8080` | Selbst gehostete Metasuche für die Websuche |

Alle Ports sind ausschließlich an Loopback gebunden.

## Voraussetzungen

- Linux mit Docker Engine und Docker Compose v2
- Von ROCm unterstützte AMD-GPU – getestet mit einer **Radeon RX 9060 XT
  16 GB** (`gfx1200`) auf **Fedora 44**, Ollama 0.40.18 / ROCm 7.2
- ~16 GB VRAM für 12B–20B-Modelle; CPU-only funktioniert, wenn die
  `devices`/`group_add`-Einträge entfernt werden, ist aber langsam
- Speicherplatz für Modelle (liegen in `./models`)

NVIDIA-GPUs werden von diesem Setup nicht abgedeckt. Dafür das reguläre
`ollama/ollama`-Image mit dem NVIDIA Container Toolkit verwenden und die
ROCm-Device-Einträge entfernen.

## Schnellstart

```bash
git clone https://github.com/JeromeTDev/local-ai.git
cd local-ai
cp .env.example .env
sed -i "s/change-me/$(openssl rand -hex 32)/" .env
mkdir -p models open-webui
docker compose up -d
```

<http://localhost:3000> öffnen und den ersten Account registrieren – er wird
Admin.

Modelle laden:

```bash
docker compose exec ollama ollama pull gemma4:12b
docker compose exec ollama ollama pull nomic-embed-text
```

Danach in Open WebUI:

1. **Admin → Einstellungen → Verbindungen → Ollama**: `http://ollama:11434`
   (über `OLLAMA_BASE_URL` vorkonfiguriert; der Wert wird beim ersten Start in
   der Datenbank gespeichert und gilt danach).
2. **Admin → Einstellungen → Websuche**: Engine `searxng`, URL
   `http://searxng:8080/search?q=<query>`.
3. **Dokumente → Embedding**: `nomic-embed-text` für RAG.

## Konfiguration

Die Einstellungen stehen in [`docker-compose.yml`](docker-compose.yml):

| Variable | Default | Zweck |
| --- | --- | --- |
| `OLLAMA_CONTEXT_LENGTH` | `16384` | Kontextfenster |
| `OLLAMA_NUM_PARALLEL` | `1` | Parallele Anfragen (VRAM-Bedarf) |
| `OLLAMA_KEEP_ALIVE` | `30m` | Modell geladen halten |
| `OLLAMA_HOST` | `0.0.0.0:11434` | Listen-Adresse im Container |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Max. Modelle im VRAM |
| `OLLAMA_NO_CLOUD` | `1` | Ollama-Cloud-Funktionen deaktivieren |
| `OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama-URL für Open WebUI |
| `ENABLE_PERSISTENT_CONFIG` | `true` | Einstellungen in der Datenbank speichern |
| `ENABLE_MEMORIES` | `true` | Open-WebUI-Memories aktivieren |
| `ENABLE_WEB_SEARCH` | `true` | Websuche aktivieren |
| `WEB_SEARCH_ENGINE` | `searxng` | Suchmaschine |
| `WEB_SEARCH_RESULT_COUNT` | `10` | Treffer pro Suche |
| `ENABLE_OPENAI_API` | `false` | OpenAI-kompatible API deaktivieren |
| `SEARXNG_SECRET` | aus `.env` | Session-Secret für SearXNG |

Alle Dienste nutzen `restart: unless-stopped`, starten also nach einem Reboot
automatisch wieder.

## Modelle für 16 GB VRAM

| Modell | Größe | Zweck |
| --- | --- | --- |
| `qwen3:8b` | ~5 GB | schneller Smoke-Test |
| `gemma4:12b` | ~8 GB | **empfohlener** Allrounder |
| `gpt-oss:20b` | ~12 GB | Reasoning |
| `nomic-embed-text` | ~0,3 GB | Embeddings für RAG |

`gemma4:12b` ist der empfohlene Default: ~8 GB, unterstützt Tools, Vision und
Audio.

## GPU / ROCm

Die Compose-Datei reicht `/dev/kfd` und `/dev/dri` durch und ergänzt die
Host-GIDs für `video`/`render`. Die Defaults (`39`/`105`) passen zu Fedora;
eigene GIDs prüfen mit:

```bash
getent group video render
```

Falls sie abweichen, `VIDEO_GID` und `RENDER_GID` in `.env` setzen.

GPU-Offload prüfen:

```bash
docker compose logs ollama | grep 'inference compute'
# library=ROCm compute=gfx1200 ... total="15.9 GiB"

docker compose exec ollama ollama ps
# PROCESSOR sollte 100% GPU zeigen
```

`HSA_OVERRIDE_GFX_VERSION` ist für `gfx1200` mit ROCm 7.2 **nicht** nötig. Nur
setzen, wenn die GPU nicht erkannt wird, z. B. `HSA_OVERRIDE_GFX_VERSION=12.0.0`.

Das Ollama-Image ist gepinnt. Zum Aktualisieren den Tag in
[`docker-compose.yml`](docker-compose.yml) ändern und
`docker compose pull ollama` ausführen.

## Daten & Backup

Bind-Mounts halten den gesamten Zustand im Projektverzeichnis:

| Pfad | Inhalt |
| --- | --- |
| `models/` | Ollama-Modelle (Blobs + Manifeste) |
| `open-webui/` | `webui.db` (Chats, User, Einstellungen), Uploads, Vector-DB, Cache |
| `.env` | SearXNG-Secret und optionale GPU-GIDs |

`models/`, `open-webui/` und `.env` sind git-ignoriert. Chat-Datenbank bei
gestopptem Container sichern:

```bash
docker compose stop open-webui
tar czf ~/open-webui-$(date +%F).tgz \
  -C . --exclude=open-webui/cache open-webui
docker compose start open-webui
```

Die Container laufen als root, daher gehören neu geschriebene Dateien in den
Bind-Mounts auf dem Host `root`. Falls nötig:
`sudo chown -R "$USER:$USER" models open-webui`.

## Sicherheit

- Alle Dienste binden an `127.0.0.1`; standardmäßig ist nichts im LAN
  erreichbar.
- Open WebUI ist mit Authentifizierung aktiviert; der erste registrierte
  Benutzer wird Admin.
- `.env` privat halten; die Datei ist git-ignoriert.
- Für Fernzugriff einen Reverse Proxy mit TLS oder ein privates Overlay-Netz
  wie Tailscale verwenden. Die Ports nicht direkt exponieren.

## Fehlerbehebung

**GPU wird nicht genutzt**

```bash
docker compose logs ollama | grep 'inference compute'
```

Erwartet: `library=ROCm compute=gfx1200 ... total="15.9 GiB"`. Fehlt die GPU,
prüfen ob `/dev/kfd` und `/dev/dri` durchgereicht werden und ob
`VIDEO_GID`/`RENDER_GID` zu `getent group video render` passen.

**Open WebUI erreicht Ollama nicht**

```bash
docker exec open-webui curl -s http://ollama:11434/api/tags
```

Beide Container müssen im selben Compose-Netz laufen (`docker compose ps`).
`OLLAMA_BASE_URL` gilt nur beim ersten Start; danach gewinnt die in der
Datenbank gespeicherte URL (**Admin → Einstellungen → Verbindungen → Ollama**).
Dasselbe gilt für die Embedding-URL unter **Dokumente**
(`rag.ollama.base_url`).

**SearXNG liefert kein JSON**

`search.formats` in [`searxng/settings.yml`](searxng/settings.yml) muss `json`
enthalten. Danach `docker compose restart searxng` ausführen.

**Port bereits belegt**

Eventuell lauscht ein natives Ollama oder ein anderer Dienst auf `11434`,
`3000` oder `8080`:

```bash
ss -tlnp | grep -E '11434|3000|8080'
```

Den Konflikt beenden oder das Host-Port-Mapping ändern.

**Rechtefehler bei `models/` oder `open-webui/`**

Siehe [Daten & Backup](#daten--backup) – die Container schreiben als root.

## Aktualisieren

```bash
docker compose pull
docker compose up -d
```

`open-webui:main` ist ein Rolling-Tag. Für reproduzierbare Deployments einen
Versions-Tag pinnen.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
