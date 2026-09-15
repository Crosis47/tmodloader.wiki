# Configuration

The deployment uses `.env` beside `docker-compose.yml`. The [commented configuration template](https://github.com/Crosis47/tmodloader/blob/master/.env.example) is the source for the values below.

## Choose who manages settings

| Mode | Behavior |
| --- | --- |
| `TMOD_CONFIG_SOURCE=env` | Environment values manage game settings. Recreate the container after editing `.env`. |
| `TMOD_CONFIG_SOURCE=web` | Environment values seed initial settings. Saved dashboard values then override matching environment values, including intentionally empty values. Save, review, and apply changes in the dashboard. |

The dashboard is independently controlled by `TMOD_WEB_ENABLED`. Set it to `0` to disable the dashboard and first-run admin setup. The source checkout defaults to `1`; this default is listed as unreleased after 2.2.0. Set the value explicitly when deploying.

Docker port mappings, mounts, credential inputs, and configuration mode remain managed outside the dashboard. After editing `.env` or Compose:

```bash
docker compose up -d
```

A plain container restart does not import a changed Compose environment. In web mode, recreating the container does not replace saved web values with new environment values.

## Custom server configuration

Set `TMOD_USECONFIGFILE=Yes` and enable the provided Compose mount for `customconfig.txt` at `/terraria-server/customconfig.txt`. The custom file's listening port must match `TMOD_PORT`. This mode changes how game configuration is supplied and restricts dashboard world/playthrough operations; use generated configuration for the standard dashboard workflow.

## Defaults reference

These defaults reflect the reviewed source template, not a guarantee about older images. An empty value is shown as *(empty)*. `*_FILE` values are paths inside the container and need matching mounts when the file is external.

For usage details, see [Networking and access](Networking-and-Access), [Worlds and playthroughs](Worlds-and-Playthroughs), [Mods and Workshop](Mods-and-Workshop), and [Backups and recovery](Backups-and-Recovery).

## Web dashboard

| Setting | Default |
| --- | --- |
| `TMOD_WEB_ENABLED` | `1` |
| `TMOD_CONFIG_SOURCE` | `env` |
| `TMOD_WEB_HOST_PORT` | `8080` |
| `TMOD_WEB_ORIGIN` | `http://localhost:8080` |
| `TMOD_WEB_TOKEN_FILE` | *(empty)* |
| `TMOD_WORKSHOP_KEY_FILE` | *(empty)* |

## Game network and access

| Setting | Default |
| --- | --- |
| `TMOD_HOST_PORT` | `7777` |
| `TMOD_PORT` | `7777` |
| `TMOD_USECONFIGFILE` | `No` |
| `TMOD_MOTD` | `A tModLoader server powered by Docker!` |
| `TMOD_PASS` | *(empty)* |
| `TMOD_PASS_FILE` | *(empty)* |
| `TMOD_MAXPLAYERS` | `8` |
| `TMOD_LANGUAGE` | `en-US` |

## World selection and generation

| Setting | Default |
| --- | --- |
| `TMOD_WORLDNAME` | `Docker` |
| `TMOD_WORLDSIZE` | `3` |
| `TMOD_WORLDEVIL` | `random` |
| `TMOD_WORLDSEED` | `Docker` |
| `TMOD_DIFFICULTY` | `1` |

## Mods and Workshop

| Setting | Default |
| --- | --- |
| `TMOD_MODS` | *(empty)* |
| `TMOD_MOD_OFFLINE_POLICY` | `use-cache` |
| `TMOD_COLLECTION_MAX_ITEMS` | `1000` |
| `TMOD_DOWNLOAD_RETRIES` | `3` |
| `TMOD_DOWNLOAD_RETRY_DELAY` | `10` |

## Backups and autosave

| Setting | Default |
| --- | --- |
| `TMOD_BACKUP_INTERVAL` | `0` |
| `TMOD_BACKUP_KEEP` | `7` |
| `TMOD_BACKUP_MIN_FREE_MB` | `1024` |
| `TMOD_AUTOSAVE_INTERVAL` | `10` |

## Runtime and diagnostics

| Setting | Default |
| --- | --- |
| `TMOD_SHUTDOWN_MESSAGE` | `Server is shutting down NOW!` |
| `TMOD_SHUTDOWN_TIMEOUT` | `90` |
| `TMOD_LOG_LEVEL` | `normal` |
| `TMOD_CRASH_LOG_LINES` | `200` |
| `TMOD_SECURE` | `0` |
| `TMOD_NPCSTREAM` | `60` |
| `TMOD_UPNP` | `0` |
| `TMOD_PRIORITY` | `1` |

## Journey permissions

| Setting | Default |
| --- | --- |
| `TMOD_JOURNEY_SETFROZEN` | `0` |
| `TMOD_JOURNEY_SETDAWN` | `0` |
| `TMOD_JOURNEY_SETNOON` | `0` |
| `TMOD_JOURNEY_SETDUSK` | `0` |
| `TMOD_JOURNEY_SETMIDNIGHT` | `0` |
| `TMOD_JOURNEY_GODMODE` | `0` |
| `TMOD_JOURNEY_WIND_STRENGTH` | `0` |
| `TMOD_JOURNEY_RAIN_STRENGTH` | `0` |
| `TMOD_JOURNEY_TIME_SPEED` | `0` |
| `TMOD_JOURNEY_RAIN_FROZEN` | `0` |
| `TMOD_JOURNEY_WIND_FROZEN` | `0` |
| `TMOD_JOURNEY_PLACEMENT_RANGE` | `0` |
| `TMOD_JOURNEY_SET_DIFFICULTY` | `0` |
| `TMOD_JOURNEY_BIOME_SPREAD` | `0` |
| `TMOD_JOURNEY_SPAWN_RATE` | `0` |

All Journey permissions use `0` for locked, `1` for host only, and `2` for everyone. They affect Journey worlds only.

## Runtime notes

- `TMOD_SHUTDOWN_TIMEOUT` is in seconds. Keep Compose `stop_grace_period` longer than this value plus shutdown overhead; the supplied file uses two minutes for the default 90-second timeout.
- `TMOD_LOG_LEVEL` accepts `quiet`, `normal`, or `debug`. `TMOD_CRASH_LOG_LINES` controls how many raw console lines are replayed on game failure; `0` disables replay.
- `TMOD_SECURE` enables additional game cheat checks with `1`; it does not provide authentication or firewall protection.
- `TMOD_NPCSTREAM` controls NPC streaming range. Keep its default unless investigating network behavior.
- `TMOD_PRIORITY` ranges from `0` (realtime) to `5` (idle). Lower values request higher priority, subject to container permissions.
- `TMOD_PASS` is the game password, not the dashboard token. Empty or `N/A` disables the game password. `TMOD_PASS_FILE` supplies a game-password file instead.
- World size, seed, evil, and difficulty only affect generation of a new world.
