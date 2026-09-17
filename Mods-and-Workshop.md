# Mods and Workshop

[![Steam Workshop search with Calamity Mod, Magic Storage, and Recipe Browser artwork and selection controls](images/dashboard-workshop.png)](images/dashboard-workshop.png)

*Reused from the refreshed README gallery: the 3.2.0 Workshop interface with demonstration search results and real public Steam titles and artwork. This is an illustrative selection, not a live authenticated search. Select the image to view full size.*

## Choose mods

`TMOD_MODS` accepts comma-separated Workshop item IDs and collections prefixed with `collection:`. For example, the format is `ITEM_ID,collection:COLLECTION_ID`; replace these placeholders with numeric Workshop IDs.

In web mode, use **Workshop** to look up an item URL or ID, review the selection, and stage changes. Review and apply the draft to restart the game with the chosen mods. In environment mode, edit `TMOD_MODS` in `.env` and recreate the container with `docker compose up -d`.

Removing an entry disables it on managed startup while retaining cached downloads. Check the dashboard and startup logs for the mods actually loaded.

Mods explicitly identified as client-only are excluded from the server selection. Workshop cards mark these entries, and the apply flow reports removed client-only mods. This filtering does not guarantee that every remaining mod is compatible with your server or world; review the confirmed loaded-mod list and console output after startup.

## Lookup versus search

- URL and ID lookup does not require a Steam API key.
- Workshop catalog search requires a Steam API key.
- Saving and loading mod profiles does not require a key.

For search, set `TMOD_WORKSHOP_KEY_FILE` to the key file's path inside the container and enable the corresponding read-only mount in Compose. The supplied example uses `/run/secrets/steam-api-key`. Recreate the container after changing mounts or environment settings.

### Enable Workshop search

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

## Download behavior

| Setting | Default | Meaning |
| --- | --- | --- |
| `TMOD_MOD_OFFLINE_POLICY` | `use-cache` | Allow available cached mods when Steam cannot be reached |
| `TMOD_DOWNLOAD_RETRIES` | `3` | Download attempts for transient failures |
| `TMOD_DOWNLOAD_RETRY_DELAY` | `10` | Seconds between attempts |
| `TMOD_COLLECTION_MAX_ITEMS` | `1000` | Maximum expanded collection items |

Use `strict` for the offline policy to fail startup when required update/download checks fail. Cache mode cannot supply a mod that has never been downloaded successfully.

Linux AMD64 uses SteamCMD for Workshop downloads; Linux ARM64 uses native DepotDownloader. The image selects the architecture-appropriate tooling.

## Mod profiles

Open **Mod profiles** to save a named running or saved-draft mod selection. Load a profile into the draft in web mode, then review and apply it. Review confirmation prompts before replacing or deleting a profile.

Profiles contain mod selections, not worlds or world settings, and do not pin mod versions. Use [Playthroughs](Worlds-and-Playthroughs) to pair selections with a world and [backups](Backups-and-Recovery) to preserve data before changing a mod pack.
