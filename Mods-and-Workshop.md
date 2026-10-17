# Mods and Workshop

[![Steam Workshop running selection with Calamity Mod, Magic Storage, and Recipe Browser artwork and selection controls](images/dashboard-workshop.png)](images/dashboard-workshop.png)

*The 3.7.5 Workshop interface with a demonstration running selection and real public Steam titles and artwork, captured October 2. No live authenticated search was performed. Select the image to view full size.*

**Show current mods** displays the running selection without reloading the Configuration editor. Since 3.7.2 its status message clears when you leave Workshop, and late lookup messages stay on that page.

In 3.6.0, separate legacy mod download and enable environment controls have been removed. Use `TMOD_MODS` for the combined Workshop selection.

## Choose mods

`TMOD_MODS` accepts comma-separated Workshop item IDs and collections prefixed with `collection:`. For example, the format is `ITEM_ID,collection:COLLECTION_ID`; replace these placeholders with numeric Workshop IDs.

In web mode, use **Workshop** to look up an item URL or ID, review the selection, and stage changes. Review and apply the draft to restart the game with the chosen mods. In environment mode, edit `TMOD_MODS` in `.env` and recreate the container with `docker compose up -d`.

Removing an entry disables it on managed startup while retaining cached downloads. Check the dashboard and startup logs for the mods actually loaded.

Mods explicitly identified as client-only are excluded from the server selection. Workshop cards mark these entries, and the apply flow reports removed client-only mods. This filtering does not guarantee that every remaining mod is compatible with your server or world; review the confirmed loaded-mod list and console output after startup.

## Lookup versus search

- URL and ID lookup does not require a Steam API key.
- Workshop catalog search and dependency checks require a Steam API key.
- Saving and loading mod profiles does not require a key.

On **Workshop**, enter a Steam Web API key and choose **Validate & save key**. The dashboard validates it with Steam, then hides the entry field; use **Replace API key** to change it. The saved key persists across restarts, is encrypted using your admin token, and is excluded from container backups. Changing or resetting the admin token requires entering the Steam key again. A saved dashboard key takes precedence over `TMOD_WORKSHOP_KEY_FILE`.

Alternatively, supply a mounted key file as described below. Recreate the container after changing mounts or environment settings.

### Supply a key through Compose

1. Save your Steam Web API key in `secrets/steam-api-key` beside your Compose file. The file should contain only the key; keep it private.
2. Add this line to `.env`:

```dotenv
TMOD_WORKSHOP_KEY_FILE=/run/secrets/steam-api-key
```

3. Add this entry to the existing `volumes` list under the `tmodloader` service, keeping the data and backup mounts:

```yaml
      - "./secrets/steam-api-key:/run/secrets/steam-api-key:ro"
```

4. Run `docker compose up -d`, then open **Workshop** and search. In web mode, stage your chosen mods, review the saved selection, and apply it to restart the game.

Without a key, use a Workshop item or collection URL/ID through the lookup controls instead.

## Show the running selection

Use **Show current mods** on Workshop to display the running selection as cards. Remove an item from its card to stage a draft, then review and apply when ready to restart. If Steam metadata is unavailable, fallback cards keep the Workshop ID and removal control available. The running selection and saved draft can differ until changes are applied.

## Review dependencies

Adding a mod checks Steam's declared requirements, including nested dependencies and collections. Review missing server items in the **Add / Cancel** dialog before staging them; client-only dependencies are excluded. Adding without a key requires acknowledging that dependencies have not been checked. These checks cannot detect undeclared requirements or version conflicts.

Staging does not change the running server. Review and apply the draft when ready to disconnect players and restart. Client-only removal notices remain available across draft edits.

## Edit mod configuration files

Open **Mod configs**, use **Find a configuration** to search filenames or folders, filter by **Location**, choose an existing file, then **Open / Reload**. In 3.8.0, discovery includes `/data/tModLoader/ModConfigs` and supported configuration files elsewhere under `/data/tModLoader`, such as `HEROsModDatabase.json` and custom mod folders. Displayed paths are relative to `tModLoader`. Game saves, logs, installed mods, and tModLoader's own settings are excluded. Files appear after their mods generate them; the editor does not create missing files.

Edit the UTF-8 content and use **Check syntax**, then **Review & save** to compare your changes before confirming **Save file**. Review is enabled only when the content has changed; line-ending differences alone do not count as edits. JSON, YAML, TOML, INI, and XML receive syntax checks; other extensions use text mode. JSON must be an object with no duplicate keys. Valid syntax does not guarantee that a mod accepts the values. Saves write directly to disk, separately from the settings draft, and use atomic writes with stale-file protection.

The editor supports files up to **4 MiB**. Above 262,144 characters (about 256 KiB for ASCII text), syntax highlighting is disabled to keep editing responsive; editing and **Check syntax** remain available. For files above 4 MiB, stop the game, edit the file directly at its location in the mounted `tModLoader` storage, then restart it.

Stop the game before editing files a mod may rewrite, such as the Hero's Mod database. Start or restart the server afterward to load the new values. Keep a backup before editing; cancelling a settings draft does not undo these file saves. Configuration changes are blocked during active administration or backup operations.

[![Mod configs page with filename search, location filter, reviewed saving, and previous-version controls](images/dashboard-mod-configs.png)](images/dashboard-mod-configs.png)

*A repository-provided editor example included with 3.8.0, showing test configuration data and a `vtest` connection label. It illustrates the controls, not a live deployment or actual mod settings. Select the image to view full size.*

### Restore the previous version

Each save that changes a file retains one previous version for that file across container restarts. Choose **Restore previous version**, review the comparison, and confirm **Restore this version** to undo the last save. Restoring also retains the version it replaces. This is per-file undo history, not a full backup or a history of every edit a mod makes.

### Resolve a file conflict

If a mod, another administrator, or a host editor changes the file after you open it, saving stops for comparison. Choose **Discard my edits and use disk version**, **Keep my edits as a new draft**, or **Combine edits with disk changes**. Combined JSON edits offer setting-level choices for conflicts; resolve any remaining conflicts and review the resulting draft before saving.

Both your edited JSON and the current disk JSON must be valid before comparison. If the disk copy is invalid, **Fix disk syntax before comparing** lets you correct it while preserving your draft. **Validate & continue** returns to comparison; corrections are not written until you review and save the final result. Another disk change requires a fresh review.

## Download behavior

| Setting | Default | Meaning | WebUI only? |
| --- | --- | --- | --- |
| `TMOD_MOD_OFFLINE_POLICY` | `use-cache` | Allow available cached mods when Steam cannot be reached | No |
| `TMOD_DOWNLOAD_RETRIES` | `3` | Download attempts for transient failures | No |
| `TMOD_DOWNLOAD_RETRY_DELAY` | `10` | Seconds between attempts | No |
| `TMOD_COLLECTION_MAX_ITEMS` | `1000` | Maximum expanded collection items | No |

Use `strict` for the offline policy to fail startup when required update/download checks fail. Cache mode cannot supply a mod that has never been downloaded successfully.

Linux AMD64 uses SteamCMD for Workshop downloads; Linux ARM64 uses native DepotDownloader. The image selects the architecture-appropriate tooling.

## Mod profiles

Open **Mod profiles** to save a named running or saved-draft mod selection. Save Workshop changes first; unsaved form edits are not included. An empty selection creates an unmodded profile. Review confirmation prompts before replacing or deleting a profile.

### Include configuration snapshots

1. Enable **Include selected configuration files** and choose the files to preserve before saving or replacing a profile. Snapshots copy the files currently on disk, regardless of whether the mod selection comes from the running game or saved draft.
2. When loading that profile in web mode, choose whether to **Restore saved configs**. Leaving this unchecked loads only its Workshop selection.
3. Choose **Load profile**, then **Review draft & restart**. Review all saved changes, including the configuration files to restore. Loading alone does not write the snapshots; they are restored after the game stops during the confirmed apply operation.

Snapshot files must still exist when loading. If a file is missing, let its mod generate it first. If a file changes on disk after staging, restoration is blocked; review the newer edits, load the profile again, and review before applying. Restored files retain their replaced versions in the editor's per-file undo history. **Cancel Changes** discards staged snapshot restoration along with the settings draft.

Select up to **64 files** totaling **16 MiB per profile**, within the editor's **4 MiB per-file** limit. Shared profile storage is limited to **32 MiB** and **50 profiles**. Snapshots can contain private mod settings and persist in your data storage; protect that storage accordingly.

[![Mod profiles page with selected configuration snapshots and restore-on-load controls](images/dashboard-profile-configs.png)](images/dashboard-profile-configs.png)

*A repository-provided profile example included with 3.8.0, using test files and a `vtest` connection label. Select the image to view full size.*

Profiles contain mod selections and optional config snapshots, not worlds or world settings, and do not pin mod versions. Collections can change on Steam. Use [Playthroughs](Worlds-and-Playthroughs) to pair selections with a world and [backups](Backups-and-Recovery) to preserve data before changing a mod pack.
