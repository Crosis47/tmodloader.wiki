# Backups and recovery

Backups save and stop the game, create an archive, and restart the game. **Players are disconnected during a backup.** Autosave writes the live world in place and does not create an archive.

## Create a backup

Open **Backups & recovery** in the dashboard and request a backup. Follow its status and confirm the server becomes healthy afterward.

[![Backups and recovery page with expanded archive contents, provenance, and runtime compatibility](images/dashboard-backups.png)](images/dashboard-backups.png)

*Use **Back up now** to create an archive. Expand an archive for details and use **Inspect & verify** to check its contents. This October 2 screenshot shows the 3.7.5 interface with a demonstration archive. Select it to view full size.*

From the Docker host:

```bash
docker compose exec --user tml:tml -T tmodloader tmod-backup backup
```

The supplied Compose deployment stores archives in `./backups`. Keep another copy on separate storage.

Each backup is a bundle directory containing `manifest.json` and `data.tar.gz`. Copy the whole bundle when moving backups; verification and restore require both files.

`/backups` must be a separate writable mount outside `/data`, as in the supplied Compose file. Backups reject symbolic links, special files, and nested filesystem mounts within the data being archived. Restore also needs enough free space in `/data` to stage the restored files alongside the originals.

## Schedule and retention

| Setting | Default | Meaning | WebUI only? |
| --- | --- | --- | --- |
| `TMOD_BACKUP_INTERVAL` | `0` | Minutes between backups in interval mode; `0` disables that mode | No |
| `TMOD_BACKUP_KEEP` | `7` | Verified backup bundles retained for this data directory and current build | No |
| `TMOD_BACKUP_MIN_FREE_MB` | `1024` | Minimum available space in MiB before beginning a backup | No |
| `TMOD_AUTOSAVE_INTERVAL` | `10` | Minutes between live saves; `0` disables scheduled autosaves | No |

Open **Configuration → Scheduling → Backup scheduling & retention** to choose an interval, every X days, or a daily, weekly, or monthly calendar schedule. Save, review, and apply the settings. The Backups page reports the next planned backup; automatic work waits for game health and other operations. See [Scheduling](Configuration#scheduling) for timezone and calendar rules and the full settings reference.

The default `TMOD_BACKUP_MODE=interval` with `TMOD_BACKUP_INTERVAL=0` leaves backups disabled. Set the interval to `1440` for approximately one backup every 24 hours; container startup or a manual backup resets it. For a fixed time, use `TMOD_BACKUP_MODE=daily`, `TMOD_BACKUP_TIME=03:00`, and `TMOD_BACKUP_TIMEZONE=UTC`. The interval setting does not disable a selected calendar mode.

Retention cleanup happens after a successful backup and restart. It preserves archives from other container builds and does not prune retained recovery originals, so total storage can exceed the configured archive count. The free-space threshold is a reserve check, not an estimate of the required archive size.

## Inspect archive contents

Select an archive name to expand its backup date, world files, last running world when recorded, enabled mods, Workshop selections, file counts, sizes, included settings/logs, and runtime compatibility. **Inspect & verify** checks the checksum and actual archive contents, including older bundles without a recorded summary. Inspection progress and errors appear beside the archive.

Check the world-identification source: a newer backup can record **Running settings at backup**, while an older backup may only report **Saved world selection (running world unconfirmed)**. A saved selection is not proof that the world was running when the archive was made.

## Runtime updates and backup compatibility

Since 3.4.0, new backups record the actual selected tModLoader runtime, which is installed separately from the image in 3.5.0 and later. Compare this runtime when inspecting compatibility; an image tag alone no longer identifies the running game version.

Player history at `/data/.tmod-control/player-history.sqlite3` is excluded from ordinary world backups and is not cleared by a world restore. Preserve the full data volume, or copy the database with the server stopped, when migrating the entire server.

Runtime caches and update checkpoints under `/data/.tmod-control/updates` are excluded from ordinary archives. Keep an independent data-volume backup for disaster recovery. Runtime checkpoint rollback is a separate workflow from archive restore; see [Recover a runtime checkpoint](Updates-and-Storage#recover-a-runtime-checkpoint). The dashboard-saved Workshop key is also excluded from container backups and may need to be entered again after recovery.

## Prepare a copy for another container build

After inspection, **Prepare for Running Container Version** appears when the archive uses the same selected tModLoader release as the running server but a different container build. Confirming creates and verifies a separate bundle for the current build, preserving the original archive and the archived world data. The copy records which archive it came from and when it was prepared. Allow enough backup storage for the copy plus the configured free-space reserve.

This does not convert between game releases. Different or unknown tModLoader versions require the matching original image/runtime environment; an image alone may not reproduce a runtime selected by the updater. If recorded tModLoader binary hashes differ, preparation is also rejected even when the version labels match. Inspect an older archive first to recover any available version information.

## Restore through the dashboard

1. Open **Backups & recovery**, expand the intended archive, and use **Inspect & verify**.
2. For a compatible archive, choose **Restore this backup** inside its expanded details. If needed, prepare a compatible copy first and inspect that copy.
3. The **Review Restore** popup verifies the archive and available space. Check the preview, then choose **Confirm restore**. The game stops while data is replaced.
4. Follow recovery progress and verify the resulting world and server health.

Restore checks the container build fingerprint. Keep the original image version or digest: an archive from another build requires a verified compatible copy or its original image. If the archive changes after inspection or preview, repeat that check before continuing. Opening the review popup does not itself restore data.

[![Review Restore dialog with archive verification, available space, Confirm restore, and Cancel](images/dashboard-restore-review.png)](images/dashboard-restore-review.png)

*Review the verified archive and storage checks before confirming. This September 16 local preview screenshot only shows the review; no restore was performed.*

The dashboard restore preserves the current admin credential. Original data is retained under `/data/.tmod-control/before-restore-*`; this is recovery material that consumes space, not part of normal archive retention.

## Interrupted restore or failed startup

Inspect the recovery status and logs. After correcting the reported startup problem, select **View game controls** under Recovery progress, then review **Restart now** on Overview. Since 3.7.1 this can retry an unhealthy game with the current data and runtime. Active operations and interrupted restores still block conflicting actions.

If `/data/.tmod-control/restore-pending` exists, a restore was interrupted. Keep the game stopped and preserve that marker and the retained original directory for manual recovery. Do not remove the marker simply to force startup; it guards partially replaced data.

## What else to keep

Keep separate copies of `.env`, the Compose file, external secrets, and custom configuration files. Container backups do not include those external deployment files. See [Updates and storage](Updates-and-Storage) for persistent-folder handling.
