# Backups and recovery

Backups save and stop the game, create an archive, and restart the game. **Players are disconnected during a backup.** Autosave writes the live world in place and does not create an archive.

## Create a backup

Open **Backups & recovery** in the dashboard and request a backup. Follow its status and confirm the server becomes healthy afterward.

[![Backups and recovery page showing Back up now, archive verification, restore review, and recovery progress](images/dashboard-backups.png)](images/dashboard-backups.png)

*Use **Back up now** to create an archive. The same page provides **Verify & preview**, restore review, and recovery progress. This preview-server screenshot shows example archive and status values; select it to view full size.*

From the Docker host:

```bash
docker compose exec --user tml:tml -T tmodloader tmod-backup backup
```

The supplied Compose deployment stores archives in `./backups`. Keep another copy on separate storage.

Each backup is a bundle directory containing `manifest.json` and `data.tar.gz`. Copy the whole bundle when moving backups; verification and restore require both files.

`/backups` must be a separate writable mount outside `/data`, as in the supplied Compose file. Backups reject symbolic links, special files, and nested filesystem mounts within the data being archived. Restore also needs enough free space in `/data` to stage the restored files alongside the originals.

## Schedule and retention

| Setting | Default | Meaning |
| --- | --- | --- |
| `TMOD_BACKUP_INTERVAL` | `0` | Minutes between backups; `0` disables scheduling |
| `TMOD_BACKUP_KEEP` | `7` | Verified backup bundles retained for this data directory |
| `TMOD_BACKUP_MIN_FREE_MB` | `1024` | Minimum available space in MiB before beginning a backup |
| `TMOD_AUTOSAVE_INTERVAL` | `10` | Minutes between live saves; `0` disables scheduled autosaves |

Set the backup interval to `1440` for approximately one backup every 24 hours. This is an interval, not a fixed time-of-day schedule; container startup or a manual backup resets it.

Retention cleanup happens after a successful backup and restart. It does not prune retained recovery originals. The free-space threshold is a reserve check, not an estimate of the required archive size.

## Restore through the dashboard

1. Open **Backups & recovery** and select the intended archive.
2. Preview and verify it. Check that it is the backup you want.
3. Review and confirm the restore. The game stops while data is replaced.
4. Follow recovery progress and verify the resulting world and server health.

Restore checks the container build fingerprint. Keep the original image version or digest: an archive from another build may require running its original image before restoring. If the archive changes after preview, preview it again.

The dashboard restore preserves the current admin credential. Original data is retained under `/data/.tmod-control/before-restore-*`; this is recovery material that consumes space, not part of normal archive retention.

## Interrupted restore or failed startup

Inspect the recovery status and logs. Use the dashboard startup retry after correcting the reported startup problem.

If `/data/.tmod-control/restore-pending` exists, a restore was interrupted. Keep the game stopped and preserve that marker and the retained original directory for manual recovery. Do not remove the marker simply to force startup; it guards partially replaced data.

## What else to keep

Keep separate copies of `.env`, the Compose file, external secrets, and custom configuration files. Container backups do not include those external deployment files. See [Updates and storage](Updates-and-Storage) for persistent-folder handling.
