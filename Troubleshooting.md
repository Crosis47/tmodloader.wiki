# Troubleshooting

## Start with status and logs

Run these from your deployment directory:

```bash
docker compose ps
docker compose logs --tail=200 tmodloader
```

Use dashboard Overview and **Backups & recovery** for health, pending changes, and recovery guidance. A running container does not by itself mean the game is ready.

## Common symptoms

| Symptom | Check and next step |
| --- | --- |
| Game waits on first boot | With WebUI enabled, complete admin setup using the code in container logs. For game-only operation, set `TMOD_WEB_ENABLED=0` and recreate the container. |
| Admin token is forgotten | Use the host-terminal reset procedure in [Web dashboard](Web-Dashboard#replace-a-forgotten-admin-token). |
| Dashboard unavailable from another computer | The supplied port is localhost-only. Use the SSH tunnel in [Networking and access](Networking-and-Access). |
| Dashboard requests fail after changing its URL | Ensure `TMOD_WEB_ORIGIN` matches the exact browser origin and recreate the container after changing `.env`. |
| Settings cannot be edited or a selection cannot load | Check `TMOD_CONFIG_SOURCE=web`. Custom configuration mode also restricts world/playthrough operations. |
| Startup reports invalid web-managed configuration with a custom file | `TMOD_USECONFIGFILE=Yes` requires `TMOD_CONFIG_SOURCE=env`. Use generated configuration if you want web-managed settings. |
| An `.env` change does not change saved web settings | Web mode preserves saved values over matching environment values. Edit and apply those settings in the dashboard. |
| Saved settings do not affect the running game | Review and apply the draft, then wait for confirmed healthy startup. |
| World evil, size, or seed appears unchanged | Generation settings only affect new worlds. Choose an unused world name. |
| Workshop search asks for a key | Search needs a mounted Steam API key; URL/ID lookup does not. See [Mods and Workshop](Mods-and-Workshop). |
| Mods fail while Steam is unavailable | Inspect download errors and offline policy. `use-cache` needs existing cached content; `strict` fails required update checks. |
| Players cannot connect | Verify healthy game startup, compatible client version/mods, host TCP port publishing, firewall, and router forwarding. |
| Backup fails before stopping the game | Check writable backup storage and available disk space against `TMOD_BACKUP_MIN_FREE_MB`. |
| Restore rejects a build mismatch | Use the original image build that created the archive. |
| Interrupted restore blocks startup | Preserve `restore-pending` and recovery originals; follow [Backups and recovery](Backups-and-Recovery). |
| Persistent folders report permission errors | Check mount paths and whether the host filesystem permits startup ownership repair to UID/GID 1000:1000. |

## Save the world manually

```bash
docker compose exec --user tml:tml -T tmodloader inject "save"
```

Check the console for completion. This updates the live world; use a backup to create an archive.

## More startup detail

Set `TMOD_LOG_LEVEL=debug` in the active configuration source and apply the change. In environment mode, recreate with `docker compose up -d`; in web mode, save and apply through Configuration. Return to `normal` after investigating if you prefer less console output.

Raw console output is retained at `/data/tModLoader/Logs/container-console.log`, which is `./data/tModLoader/Logs/container-console.log` with the supplied Compose mounts. Dashboard console history also provides retained console runs. Inspect these when the displayed Docker log excerpt omits the failure details.

## Report a problem

Include the image tag or digest, host architecture, game readiness/status, relevant logs, configuration mode, and steps that reproduce the issue. Remove passwords, admin/setup tokens, API keys, and other private information before sharing.

[Open an issue](https://github.com/Crosis47/tmodloader/issues). Follow the project's [security reporting instructions](https://github.com/Crosis47/tmodloader/blob/master/SECURITY.md) for vulnerabilities.
