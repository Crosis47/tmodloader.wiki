# Web dashboard

The dashboard provides server status and administrative controls and is enabled by default in **3.0.0** (`TMOD_WEB_ENABLED=1`). First-run setup uses a one-time code from container logs, and the game waits until setup is complete. Set `TMOD_WEB_ENABLED=0` to opt out. See [Getting started](Getting-Started).

## Access and credentials

The supplied Compose deployment exposes the dashboard at `http://SERVER-IP:8080` on your LAN, or [http://localhost:8080](http://localhost:8080) on the Docker host. Use your admin token to sign in. Tokens must contain 8–256 non-whitespace ASCII characters; the container stores an Argon2id hash, by default at `/data/admin/token.argon2`.

`TMOD_WEB_TOKEN_FILE` optionally selects an existing hash file inside the container. It must contain an Argon2id hash, not a plaintext token, and requires a matching mount when supplied externally.

Remote access is covered in [Networking and access](Networking-and-Access).

## Dashboard preview

[![Server overview showing health, world, players, and recovery status](images/dashboard-overview.png)](images/dashboard-overview.png)

*Overview brings game health, the active world, connected players, and pending recovery or settings activity together. Captured from the local preview with the 3.2.0 dashboard code; the older container label, world names, and status values are examples. Select it to view full size.*

## Replace a forgotten admin token

For the default credential stored in `/data/admin/token.argon2`, run this from an interactive terminal on the Docker host:

```bash
docker compose exec --user tml:tml tmodloader python3 /terraria-server/admin_auth.py setup
docker compose restart tmodloader
```

The setup command prompts for the new token twice without displaying it and writes its hash. Run the restart only after setup reports success; restarting interrupts the game and makes the dashboard load the new credential. Sign in with the new token afterward. Do not add `-T`: this command requires an interactive terminal.

If `TMOD_WEB_TOKEN_FILE` points to an externally mounted read-only hash file, replace that hash through your host-side secret provisioning process instead. The container cannot overwrite a read-only mount. Restart after updating the credential. Do not delete the data directory to reset dashboard access.

## Dashboard sections

| Section | Purpose |
| --- | --- |
| Overview | Read server health, world, players, mods, and pending-action summaries |
| Players | Refresh player information, announce messages, and review kick or ban actions |
| Worlds | Expand world metadata and uptime, open New World, switch worlds, and manage Journey permissions |
| Backups & recovery | Expand archive details, inspect compatibility, prepare compatible copies, and review restores |
| Configuration | Edit supported settings in web mode; world creation and Journey controls are on Worlds |
| Workshop | Look up mods and collections and stage mod selections |
| Playthroughs | Save and load a world with its mod and world/Journey selections |
| Mod profiles | Save and load named mod selections |
| Interactive console | Read game output and send server commands |

## Understand the settings workflow

Set `TMOD_CONFIG_SOURCE=web` to edit managed settings and load selections. `env` mode still allows monitoring, console, and backup controls.

1. Edit a value or select a world/mod selection.
2. Save or stage the changes. Unsaved edits have not yet been stored.
3. Select **Review saved changes** to compare running and saved values, including world and Journey settings changed outside Configuration. Unsaved form edits are not included.
4. Use **Review & apply** or the page's review-and-restart control.
5. Follow progress until the game returns to a healthy state.

Applying changes restarts the game and disconnects players. Amber cards identify unsaved edits; blue cards identify saved-but-not-applied settings. The attention banner shows a saved-change reminder only when the saved values differ from the running settings. If another session changed settings, refresh and review the current draft before trying again.

## Player and console actions

Refresh Players before acting on a player. A message such as “Kick command sent” confirms delivery of the command; check subsequent activity and player state for the result.

The interactive console sends native game-server commands. A save writes the live world but does not create a backup archive. Use [Backups and recovery](Backups-and-Recovery) for a recoverable archive.
