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

The supplied Compose file uses `ghcr.io/crosis47/tmodloader:latest`. To update that deployment:

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 tmodloader
```

This restarts the server. Verify health, the selected world, loaded mods, and a client connection afterward.

For a controlled deployment, use a specific published image tag or digest from the project's release/package pages in the Compose `image` field. A digest is the immutable image identifier.

## Container and tModLoader versions

The container project has its own version in `VERSION`. Release metadata and exact image tags also identify the bundled tModLoader version and release channel. Updating the container can therefore change both container behavior and the game runtime; check both versions when troubleshooting client compatibility.

The source checkout can contain unreleased changes. Consult the release matching your image when a setting or feature differs from this wiki.

## Recovery after an update

Stop and investigate if the new server cannot load your world or mods. Retain the failed state and backup. Returning to an older image alone does not reverse changes already made to persistent data. Use the original image build and its compatible backup when restoration is needed, following [Backups and recovery](Backups-and-Recovery).
