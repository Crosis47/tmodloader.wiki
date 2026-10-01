# Configuration

The deployment uses `.env` beside `docker-compose.yml`. The [commented configuration template](https://github.com/Crosis47/tmodloader/blob/master/.env.example) is the source for the values below.

## Choose who manages settings

| Mode | Behavior |
| --- | --- |
| `TMOD_CONFIG_SOURCE=env` | Environment values manage game settings. Recreate the container after editing `.env`. |
| `TMOD_CONFIG_SOURCE=web` | Environment values seed initial settings. Saved dashboard values then override matching environment values, including intentionally empty values. Save, review, and apply changes in the dashboard. |

The dashboard is independently controlled by `TMOD_WEB_ENABLED`, which defaults to `1` since **3.0.0**. First startup waits for dashboard admin setup before starting the game. Set it to `0` to disable the dashboard and setup step for unattended game-only startup. The supplied `.env.example` selects `TMOD_CONFIG_SOURCE=web`; the application falls back to `env` when the variable is omitted. Set `env` explicitly for environment-managed settings.

Docker port mappings, mounts, credential inputs, and configuration mode remain managed outside the dashboard. After editing `.env` or Compose:

```bash
docker compose up -d
```

A plain container restart does not import a changed Compose environment. In web mode, recreating the container does not replace saved web values with new environment values.

## Change the game password

In web mode, open **Configuration → Server configuration → Server password** and choose **Change password** or **Remove password**. Enter a new value when changing it, then **Save staged settings**, review the saved draft, and **Review & apply**. Applying restarts the game and disconnects players. **Keep existing password** leaves any saved password draft unchanged.

The password is hidden and is never returned by the settings API. A saved dashboard password, including an empty value, overrides `TMOD_PASS` and `TMOD_PASS_FILE` on later starts. Removing the password lets players join without one. This does not change the dashboard admin token. In env mode, manage the password through the environment or mounted password file; custom configurations supply it in their own file.

[![Server password section showing the change-password option and a hidden new value](images/dashboard-password.png)](images/dashboard-password.png)

*The 3.6.0 Configuration interface with a demonstration password entry. No live password was changed. Select the image to view full size.*

## Custom server configuration

Set `TMOD_USECONFIGFILE=Yes` with `TMOD_CONFIG_SOURCE=env` and add the optional mount from the [full Compose template](https://github.com/Crosis47/tmodloader/blob/master/docker-compose.yml) for `customconfig.txt` at `/terraria-server/customconfig.txt`. **Custom configuration and `TMOD_CONFIG_SOURCE=web` cannot be combined; startup fails with that combination.** The dashboard can remain enabled for monitoring and other available controls.

The custom file supplies native game settings instead of the generated configuration. Put its game password and world selection in that file; `TMOD_PASS` and `TMOD_PASS_FILE` are used by generated configuration. Its listening port must match `TMOD_HOST_PORT` with the supplied Compose file, which passes that value to the game as `TMOD_PORT`. Use generated configuration for dashboard-managed settings, world switching, and playthrough loading.

## Scheduling

In web mode, open **Configuration → Scheduling** to manage **Backup scheduling & retention**, **Autosave**, and **Scheduled restarts**. Save staged settings, review the differences, and apply them to activate the schedule. In env mode, edit the corresponding `.env` values and recreate the container.

Backup and restart modes are Disabled, Every X minutes, Every X days, Daily, Weekly, and Monthly. Calendar modes use a 24-hour time and an IANA timezone such as `America/New_York`; the next-run status also shows your browser's local time. Monthly days beyond the end of a month use its last day. When daylight saving time changes, repeated times use the first occurrence and missing times shift forward by the clock-change gap.

For example, select Daily backups at `03:00` in `UTC`, and Weekly restarts on Sunday at `04:00` in `America/New_York`. These are independent schedules. Restarts wait for a healthy game and other operations to finish. The scheduled time starts the warning; the game saves and stops after the configured delay. Scheduled restarts preserve running settings and the installed runtime without applying drafts or checking updates. Players disconnect during backups and restarts; autosave keeps them connected.

Restart countdown values are remaining seconds, such as `300,60,10`; values above the warning delay are skipped. An empty countdown disables countdown announcements, and an empty restart message omits the initial announcement. On Overview, review **Postpone restart** or **Skip once / cancel countdown** before saving starts. Postpone accepts 1–1440 minutes; skip affects this occurrence or cancels a manual countdown while keeping the recurring schedule. See [immediate controls](Web-Dashboard#save-and-restart-controls).

Autosave defaults to every 10 minutes. Its message can be empty for silent saves; autosave does not create a backup archive. Docker shutdown uses a separate warning message and delay. Keep `stop_grace_period` longer than shutdown delay plus shutdown timeout and overhead.

[![Configuration Scheduling showing backup, autosave, and restart settings](images/dashboard-scheduling.png)](images/dashboard-scheduling.png)

*The 3.6.0 Scheduling interface captured September 26 with demonstration daily backups and weekly restarts. No live schedule was changed. Select the image to view full size.*

## Defaults reference

These defaults reflect the **3.7.2** configuration template. An empty value is shown as *(empty)*. `*_FILE` values are paths inside the container and need matching mounts when the file is external.

For usage details, see [Networking and access](Networking-and-Access), [Worlds and playthroughs](Worlds-and-Playthroughs), [Mods and Workshop](Mods-and-Workshop), and [Backups and recovery](Backups-and-Recovery).

## Web dashboard

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_WEB_ENABLED` | `1` | 1 enables the dashboard and first-run admin setup; 0 disables both. |
| `TMOD_CONFIG_SOURCE` | `web` | Template default: saved dashboard settings. Set env for environment-managed settings; env is also the fallback if omitted. |
| `TMOD_WEB_PORT` | `8080` | Dashboard listener inside the container, from 1 to 65535. Managed outside the dashboard; recreate after changing it and update the mapping. |
| `TMOD_HEALTH_START_PERIOD` | `60s` | Supplied Compose startup grace period. Use 30m for slow headless first-start downloads or world generation. |
| `TMOD_WEB_HOST_PORT` | `8080` | Dashboard port published on the Docker host for LAN access by supplied Compose. |
| `TMOD_WEB_ORIGIN` | *(empty)* | Automatically accept the server IP or localhost with its browser port. For a hostname or reverse proxy, set the exact origin, including scheme and non-default port. |
| `TMOD_WEB_TRUSTED_PROXY` | *(empty)* | Optional single proxy IP as seen by the container. That proxy must overwrite X-Forwarded-For with one client IP, set X-Forwarded-Proto to http or https, and preserve Host. No wildcard or proxy chain. |
| `TMOD_WEB_TOKEN_FILE` | *(empty)* | Optional path inside the container to an existing Argon2id admin hash file. |
| `TMOD_WORKSHOP_KEY_FILE` | *(empty)* | Optional Steam API key file inside the container for search and dependency checks. A key validated and saved on Workshop takes precedence. |

## Game network and access

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_HOST_PORT` | `7777` | Supplied Compose uses this for both the published TCP game port and internal listener, passing it as TMOD_PORT. |
| `TMOD_USECONFIGFILE` | `No` | Yes uses the mounted customconfig.txt; No uses generated server configuration. |
| `TMOD_MOTD` | `A tModLoader server powered by Docker!` | Message displayed to players when they join the server. |
| `TMOD_PASS` | *(empty)* | Initial game password; empty or N/A disables it. Saved web passwords take precedence. Separate from the admin token. |
| `TMOD_PASS_FILE` | *(empty)* | Optional game-password file path inside the container; mount the file separately. |
| `TMOD_MAXPLAYERS` | `8` | Maximum simultaneous players allowed, from 1 to 255. |
| `TMOD_LANGUAGE` | `en-US` | Language code for server messages, such as en-US. |

`TMOD_PORT` remains supported for the internal game listener (image default `7777`) with custom or older Compose mappings. The current template omits it from `.env` because Compose sets it from `TMOD_HOST_PORT`; a separate `.env` value does not override that explicit mapping.

## World selection and generation

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_WORLDNAME` | `Docker` | Selects the world file by name. A different name may create a new world if no matching file exists. Do not include path separators. |
| `TMOD_WORLDSIZE` | `3` | Used only when creating a world: 1 small, 2 medium, 3 large. |
| `TMOD_WORLDEVIL` | `random` | Random, Corruption, or Crimson. To change evil in the WebUI, choose an unused world name, stage the settings, and apply changes. Apply saves and stops the game, disconnects players, creates the new world, and restarts. Existing worlds are never converted; a matching name loads that world. Custom evil requires a name of at most 26 characters and seed of at most 39 characters. Special seeds and mods may generate both evils or alter generation. |
| `TMOD_WORLDSEED` | `Docker` | Seed used when generating a new world. Changing it does not regenerate the current world. |
| `TMOD_DIFFICULTY` | `1` | Used when creating a world: 0 Classic, 1 Expert, 2 Master, 3 Journey. |

## Mods and Workshop

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_MODS` | *(empty)* | Comma-separated Workshop mod IDs or collection:ID entries. Removing an entry disables it on managed startup but keeps cached downloads. |
| `TMOD_MOD_OFFLINE_POLICY` | `use-cache` | use-cache allows startup with available cached mods when Steam cannot be reached. strict fails if required update/download checks fail. |
| `TMOD_COLLECTION_MAX_ITEMS` | `1000` | Maximum items allowed while expanding Workshop collections, from 1 to 1000. Limits unexpectedly large collections. |
| `TMOD_DOWNLOAD_RETRIES` | `3` | Maximum attempts for transient Steam Workshop download failures, from 1 to 20. |
| `TMOD_DOWNLOAD_RETRY_DELAY` | `10` | Time to wait between failed download attempts, from 0 to 600 seconds. |

## Backups and autosave

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_BACKUP_INTERVAL` | `0` | Minutes between backups in interval mode; 0 disables that mode. 1440 runs approximately every 24 hours. The interval resets on container start or after a manual backup. |
| `TMOD_BACKUP_KEEP` | `7` | Number of verified backup bundles to keep for this data directory and current build. Cleanup runs only after a successful backup and restart; other-build archives and recovery originals are not pruned. |
| `TMOD_BACKUP_MIN_FREE_MB` | `1024` | Refuse a backup before stopping the game when /backups has less free space than this threshold. 1024 means 1 GiB. This is not an archive-size estimate; 0 disables the threshold. |
| `TMOD_AUTOSAVE_INTERVAL` | `10` | Send a save command at this interval. 0 disables scheduled autosaves. Saves update the world in place; they do not create backup archives. |
| `TMOD_BACKUP_MODE` | `interval` | Choose disabled, minutes, every X days, daily, weekly, or monthly. Interval mode preserves the existing backup interval. Cold backups disconnect players, save, archive, and restart the game. |
| `TMOD_BACKUP_DAYS` | `7` | Used in days mode. Each day is 24 hours. The timer resets on container startup, configuration apply, and after any backup attempt. |
| `TMOD_BACKUP_WEEKDAY` | `sunday` | Used for weekly backups at the selected backup time and timezone. |
| `TMOD_BACKUP_MONTHDAY` | `1` | Used for monthly backups. Choose 1 through 31; shorter months use their last day. |
| `TMOD_BACKUP_TIME` | `03:00` | Daily, weekly, and monthly backups use this 24-hour HH:MM time. Busy or unhealthy servers defer the backup. |
| `TMOD_BACKUP_TIMEZONE` | `UTC` | Use UTC or an IANA timezone such as America/New_York. Missing daylight-saving times shift forward; repeated times use their first occurrence. |
| `TMOD_AUTOSAVE_MESSAGE` | `Scheduled world save starting.` | Chat message sent before each scheduled save. Leave empty to save silently. The autosave interval controls the schedule; 0 disables scheduled saves. Save the draft and apply to activate changes. |

## Scheduled restarts

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_RESTART_MODE` | `disabled` | Choose disabled (default), minutes, every X days, daily, weekly, or monthly. Save the draft and apply to activate changes. Busy or unhealthy servers defer the restart until ready. |
| `TMOD_RESTART_INTERVAL` | `0` | Used in interval mode only. 0 disables interval restarts; 1440 is approximately every 24 hours. The timer resets whenever the game starts, including after backups or applying settings. |
| `TMOD_RESTART_DAYS` | `7` | Used in every-X-days mode. Enter 1 through 3650; each day is exactly 24 hours. The timer resets whenever the game starts, including after backups or applying settings. It does not use the calendar time or timezone. |
| `TMOD_RESTART_WEEKDAY` | `sunday` | Used in weekly mode. Choose the weekday on which the restart warning begins, at the selected time in the selected timezone. |
| `TMOD_RESTART_MONTHDAY` | `1` | Used in monthly mode. Choose 1 through 31. If a month has fewer days, use its last day: 31 becomes February 28 or 29, for example. |
| `TMOD_RESTART_TIME` | `04:00` | Used for daily, weekly, and monthly schedules. Enter HH:MM in 24-hour format, such as 04:00, in the restart timezone below. The warning starts at this time; the game stops after the warning delay. |
| `TMOD_RESTART_TIMEZONE` | `UTC` | Used for daily, weekly, and monthly schedules. Use UTC or an IANA timezone such as America/New_York. A skipped daylight-saving time shifts forward by the clock-change gap; a repeated time runs at its first occurrence only. |
| `TMOD_RESTART_DELAY` | `60` | Wait after the scheduled restart announcement before saving and stopping the game. Default: 60; 0 restarts immediately. This delay is separate from the Docker shutdown warning delay. |
| `TMOD_RESTART_COUNTDOWN` | `300,60,10` | Comma-separated remaining times, such as 300,60,10. Warnings longer than the restart delay are skipped. Leave empty to disable countdown chat messages; the initial announcement is controlled separately. |
| `TMOD_RESTART_MESSAGE` | `Scheduled server restart soon. Please prepare to disconnect.` | Chat message sent when a scheduled restart becomes due, before the warning delay. Leave empty to omit the announcement. Players will still disconnect when the game restarts. |

## Startup runtime updates

These settings are managed through `.env`/Compose even in web mode. Recreate the container after changing them. See [Updates and storage](Updates-and-Storage#startup-runtime-updates) for compatibility tests, restart controls, and recovery.

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_AUTO_UPDATE` | `1` | Check and stage supported runtime updates at startup. 0 keeps an installed runtime and uses in-place Workshop startup behavior; first installation still requires internet access. |
| `TMOD_UPDATE_CHANNEL` | *(empty)* | Inherit the image's stable/preview channel; set stable or preview explicitly to override. This optional setting is commented out in the template. |
| `TMOD_UPDATE_VERSION` | *(empty)* | Pin an exact supported tModLoader release. Older versions require checkpoint recovery rather than a downgrade pin. |
| `TMOD_UPDATE_MIN_FREE_MB` | `1024` | Extra free data-volume space in MiB, beyond space for three copies of game data. |
| `TMOD_UPDATE_TEST_TIMEOUT` | `600` | Maximum copied-world compatibility test/live readiness wait in seconds. Increase for large modded worlds. |

## Runtime and diagnostics

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_SHUTDOWN_MESSAGE` | `Server is shutting down NOW!` | Chat message sent to players when Docker requests a graceful container shutdown. |
| `TMOD_SHUTDOWN_TIMEOUT` | `90` | How long to wait after requesting a save-and-exit before forced termination. Keep Docker’s stop_grace_period longer than this value plus `TMOD_SHUTDOWN_DELAY` and shutdown overhead. |
| `TMOD_LOG_LEVEL` | `normal` | quiet reduces routine output; normal shows standard output; debug shows detailed output. Complete raw output remains in the persistent console log. |
| `TMOD_CRASH_LOG_LINES` | `200` | Number of raw console lines replayed when the game fails. 0 disables crash replay; debug already shows raw output. |
| `TMOD_SECURE` | `0` | 0 disables Terraria’s additional cheat checks; 1 enables them. This is not authentication or a firewall. |
| `TMOD_NPCSTREAM` | `60` | Controls NPC streaming to clients, from 0 to 1000. Leave the default unless tuning network behavior. |
| `TMOD_UPNP` | `0` | 0 disables automatic router port mapping; 1 requests it. Docker port publishing and firewall rules still need host configuration. |
| `TMOD_PRIORITY` | `1` | Server scheduling priority, from 0 (realtime) to 5 (idle). Lower values request higher priority; container permissions may limit this. Prefer the default unless diagnosing performance. |
| `TMOD_SHUTDOWN_DELAY` | `3` | Wait after the shutdown announcement before requesting save-and-exit when Docker stops the container. Default: 3; 0 skips the delay. Keep Docker stop_grace_period longer than this delay plus the graceful shutdown timeout and shutdown overhead. Dashboard restarts and backups use their own stop flow. |
| `TMOD_LOG_RETENTION_DAYS` | `30` | Remove archived console logs older than this many days. Default: 30; 0 disables age-based cleanup. The current and previous console logs and tModLoader own logs are kept. |
| `TMOD_LOG_HISTORY_MAX_MB` | `512` | Remove oldest archived console logs until history fits this budget. Default: 512; 0 disables the size limit. Current and previous console logs are separate from this budget. |
| `TMOD_LOG_ROTATE_MB` | `64` | Rotate the current console log at this size so one long server session cannot grow it indefinitely. Default: 64. Cleanup runs at startup, rotation, and periodically while output is received. |

## Journey permissions

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_JOURNEY_SETFROZEN` | `0` | Freeze time: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SETDAWN` | `0` | Set dawn: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SETNOON` | `0` | Set noon: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SETDUSK` | `0` | Set dusk: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SETMIDNIGHT` | `0` | Set midnight: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_GODMODE` | `0` | God mode: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_WIND_STRENGTH` | `0` | Wind strength: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_RAIN_STRENGTH` | `0` | Rain strength: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_TIME_SPEED` | `0` | Time speed: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_RAIN_FROZEN` | `0` | Freeze rain: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_WIND_FROZEN` | `0` | Freeze wind: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_PLACEMENT_RANGE` | `0` | Extended placement range: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SET_DIFFICULTY` | `0` | Adjust difficulty: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_BIOME_SPREAD` | `0` | Biome spread: 0 locked, 1 host only, 2 everyone. |
| `TMOD_JOURNEY_SPAWN_RATE` | `0` | Enemy spawn rate: 0 locked, 1 host only, 2 everyone. |

All Journey permissions use `0` for locked, `1` for host only, and `2` for everyone. They affect Journey worlds only. In web mode, manage **Server Journey defaults** and per-world overrides on **Worlds**, not Configuration. Existing global permissions seed the initial defaults. Saved overrides persist across world switches and restarts; see [Journey permissions](Worlds-and-Playthroughs#journey-permissions).

## Runtime notes

- `TMOD_SHUTDOWN_TIMEOUT` is in seconds. Keep Compose `stop_grace_period` longer than this value plus `TMOD_SHUTDOWN_DELAY` and shutdown overhead; the supplied file uses two minutes for the default 90-second timeout.
- `TMOD_LOG_LEVEL` accepts `quiet`, `normal`, or `debug`. `TMOD_CRASH_LOG_LINES` controls how many raw console lines are replayed on game failure; `0` disables replay.
- `TMOD_SECURE` enables additional game cheat checks with `1`; it does not provide authentication or firewall protection.
- `TMOD_NPCSTREAM` controls NPC streaming range. Keep its default unless investigating network behavior.
- `TMOD_PRIORITY` ranges from `0` (realtime) to `5` (idle). Lower values request higher priority, subject to container permissions.
- `TMOD_PASS` is the game password, not the dashboard token. Empty or `N/A` disables the game password. `TMOD_PASS_FILE` supplies a game-password file instead.
- World size, seed, evil, and difficulty only affect generation of a new world.
