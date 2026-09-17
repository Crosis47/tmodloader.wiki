# Updates and storage

## Persistent folders

The supplied Compose file mounts:

| Host path | Container path | Contents |
| --- | --- | --- |
| `./data` | `/data` | Worlds, mods, mod configuration, dashboard settings, and logs |
| `./backups` | `/backups` | Container backup archives |

Use dedicated writable folders. Startup prepares ownership for the runtime user, including Linux host ownership changes to UID/GID `1000:1000`. The game and dashboard then run as the non-root `tml` user.

Keep these folders across container replacement. Do not share one live data directory between instances or mount an unrelated host directory where recursive ownership changes would be inappropriate.

## Before updating

1. Read the [release notes](https://github.com/Crosis47/tmodloader/releases) and [changelog](https://github.com/Crosis47/tmodloader/blob/master/CHANGELOG.md).
2. Create a verified [backup](Backups-and-Recovery).
3. Record the current image version or digest and retain access to it; restores check the originating build.
4. Keep copies of Compose, `.env`, and externally mounted configuration or secret files.
5. Arrange for clients to use a compatible tModLoader version and mod selection.

## Update the image

### Upgrading from 2.x

Version 3.0.0 changes the default startup experience: the WebUI is enabled, and a server without an existing admin credential waits for first-run setup before launching the game.

Before pulling the new image, choose the intended behavior in your deployment:

| Deployment | Configuration and startup |
| --- | --- |
| Game-only, unattended server | Explicitly set `TMOD_WEB_ENABLED=0` in `.env`, or in your existing Compose environment. This skips dashboard setup. |
| Dashboard with no existing credential | Use `TMOD_WEB_ENABLED=1`, expose the dashboard privately, start the container, then complete setup using the code in its logs. Game startup continues automatically. |
| Dashboard with an existing valid credential | Keep the persistent data directory and any external credential mount. The existing credential is reused. |

The current `.env.example` selects `TMOD_CONFIG_SOURCE=web`. Set it explicitly to `env` if you want environment-managed game settings; `env` is the application fallback when omitted. Existing saved web values retain precedence over matching environment values.

The supplied 3.0.0 Compose file loads `.env` with `env_file` and uses image defaults for initialization. If keeping an older Compose file, review explicit `environment` entries: those override values supplied by `env_file`, including `TMOD_WEB_ENABLED`. If adopting the new file, carry over your deployment's ports, mount paths, and optional secret/custom-configuration mounts. Keep the same data and backup directories.

Follow the backup preparation above, then the image update commands below. If startup waits at admin setup, follow [Getting started](Getting-Started#3-start-the-container).

### Upgrading existing deployments

Updating an image does not replace your Compose file or `.env`. Compare those files with the current templates before adopting new defaults:

- The current template selects `web` mode. Keep an explicit `env` setting for environment-managed deployments or custom configuration files.
- Since 3.1.0, supplied Compose publishes the dashboard for direct LAN access instead of binding only to localhost. Keep the loopback mapping if you want tunnel-only access. Empty `TMOD_WEB_ORIGIN` supports IP/port access; hostnames and proxies need the settings in [Networking and access](Networking-and-Access).
- Version 3.1.1 improves first-run validation and fixes creation of world names containing spaces. Existing worlds remain preserved.
- Version 3.2.0 moves creation and Journey permissions to Worlds, adds world metadata and uptime, and places restore controls inside expanded archive details. Existing global Journey values seed the server defaults; per-world overrides persist with `/data`.
- World uptime starts being recorded with this feature; prior play sessions are not reconstructed. Backup retention now preserves archives from other builds, which can increase storage use.

Inspect older backups after upgrading. When their tModLoader release matches, you can prepare a verified copy for the current build; unknown or different releases still require the original image. See [Backups and recovery](Backups-and-Recovery#prepare-a-copy-for-another-container-build).

### Pull and recreate

The supplied Compose file uses `ghcr.io/crosis47/tmodloader:latest`. To update that deployment:

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 tmodloader
```

This restarts the server. Verify health, the selected world, loaded mods, and a client connection afterward.

For a controlled deployment, use a numbered image tag or digest in the Compose `image` field, as described below. A digest is the immutable image identifier.

## Image tags and channels

Starting with 3.0.1, GitHub Release tags and numbered Docker image tags match the container version. The bundled tModLoader version is recorded in release notes and image labels, rather than appended to the tag.

| Image tag | Selects |
| --- | --- |
| `ghcr.io/crosis47/tmodloader:3.2.0` | Numbered stable release 3.2.0 |
| `ghcr.io/crosis47/tmodloader:3.2.0-preview` | Numbered preview release 3.2.0 |
| `ghcr.io/crosis47/tmodloader:latest` | Moving stable-channel alias; supplied Compose default |
| `ghcr.io/crosis47/tmodloader:preview` | Moving preview-channel alias |

Only `latest` and `preview` are updated as moving channel aliases. The `stable` image tag is no longer updated on GHCR or Docker Hub. If your Compose file uses `:stable`, change it to `:latest` to keep following tested stable builds, or select a numbered version for controlled updates, then pull and recreate the container. The stable release channel itself is unchanged.

To select the numbered stable version, set this under the `tmodloader` service in Compose:

```yaml
image: ghcr.io/crosis47/tmodloader:3.2.0
```

Use the digest listed in the release notes when you need an immutable reference. Each newly packaged upstream tModLoader release now requires a container version bump. Do not construct the older combined container/tModLoader tag format for new releases.

### Docker Hub

The [3.2.0 release](https://github.com/Crosis47/tmodloader/releases/tag/3.2.0) also provides a verified AMD64/ARM64 image on [Docker Hub](https://hub.docker.com/r/crosis47/tmodloader). To use it, replace only the Compose image line:

```yaml
image: crosis47/tmodloader:3.2.0
```

Keep the same ports, environment file, and persistent mounts. The release records matching tested multi-platform digests for its GHCR and Docker Hub images. Check each release's published-image details for registry availability; do not assume every historical tag was mirrored.

For moving Docker Hub tags, use `crosis47/tmodloader:latest` for stable builds or `crosis47/tmodloader:preview` for preview builds. A mirror retry updates an alias only when the corresponding GHCR alias still points to that release, so retrying an older release does not move the channel backward.

### Drydock version updates

For a numbered stable image managed by Drydock, add this under the service to limit version updates to stable container tags:

```yaml
labels:
  - 'dd.tag.include=^[0-9]+\.[0-9]+\.[0-9]+$$'
```

The double dollar sign preserves the regex end anchor through Compose interpolation. Review the matching GitHub Release before applying an update.

The [stable 3.2.0 release](https://github.com/Crosis47/tmodloader/releases/tag/3.2.0) packages tModLoader **v2026.07.3.0**. Check the [preview release notes](https://github.com/Crosis47/tmodloader/releases/tag/3.2.0-preview) before selecting preview and coordinate client versions with players.

## Container and tModLoader versions

The container project has its own version in `VERSION`. Release notes and image labels identify its bundled tModLoader version; the `-preview` tag suffix identifies preview builds. Updating the container can change both container behavior and the game runtime, so check both versions when troubleshooting client compatibility.

This wiki targets container 3.2.0. Consult the release matching your image when a setting or feature differs from these instructions. The refreshed README screenshots use demonstration data; older dialog captures retain their preview labels. Screenshot values are examples, not evidence of a running deployment.

## Recovery after an update

Stop and investigate if the new server cannot load your world or mods. Retain the failed state and backup. Returning to an older image alone does not reverse changes already made to persistent data. Use the original image build and its compatible backup when restoration is needed, following [Backups and recovery](Backups-and-Recovery).
