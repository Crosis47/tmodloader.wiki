# Worlds and playthroughs

## Select or create a world

`TMOD_WORLDNAME` selects an existing world by name or creates a world if that name is missing. Do not include path separators in the name.

In web mode, open **Worlds**. Choose **New World** to open the creation dialog, enter an unused name and generation options, then choose **Review & create** and review the restart confirmation. To load a saved world, use its **Switch** button, review the draft, and apply. The active world has a status badge instead of a Switch button. Applying saves and stops the game, disconnecting players. In environment mode, update `.env` and run `docker compose up -d`.

[![Worlds page with expanded saved-world metadata, uptime, Journey actions, and draft controls](images/dashboard-worlds.png)](images/dashboard-worlds.png)

*Select a world name to expand its details. This October 2 screenshot shows the 3.7.5 interface with demonstration world metadata, uptime, and unused-world deletion controls. Select any screenshot to view full size.*

## Saved-world details and uptime

Expand a world to see its saved dimensions, difficulty, evil, seed, creation date, Hardmode status, special seeds, spawn and dungeon coordinates, and `.wld`/`.twld` file details. These values reflect its last save; mods can add progression beyond the base-game metadata. Expanded rows stay open during refreshes.

**Current session uptime** starts when the world finishes loading and resets on a game restart or world switch. **Total uptime** accumulates loaded time across sessions and persists with the data directory. Tracking begins with this feature; earlier sessions are not included. Totals are checkpointed every five seconds and on normal shutdown, so an abrupt termination can lose up to five seconds. Inactive worlds show **Not active** for the current session and retain their totals. This measures server world uptime, not player playtime.

Metadata supports world formats 194–279. An unsupported or unreadable header shows an explanation; file details and available world-selection controls remain usable. The list does not verify world integrity or mod compatibility.

## Delete an unused world

Use the world's delete action and review the confirmation before removing it. Running worlds and worlds selected in the saved draft are protected. Switch to another world and clear or change a draft selection before deleting the old one. Keep a verified backup if you may need the world again; a playthrough stores a selection, not a copy of its files.

## Generation options

[![New World dialog with name, size, difficulty, evil, seed, and review controls](images/dashboard-new-world.png)](images/dashboard-new-world.png)

*World creation opens in a dialog on Worlds. This September 16 preview capture uses example server values and an older container version label.*

| Setting | Values | Default |
| --- | --- | --- |
| `TMOD_WORLDNAME` | World name | `Docker` |
| `TMOD_WORLDSIZE` | `1` small, `2` medium, `3` large | `3` |
| `TMOD_DIFFICULTY` | `0` Classic, `1` Expert, `2` Master, `3` Journey | `1` |
| `TMOD_WORLDEVIL` | `random`, `corruption`, `crimson` | `random` |
| `TMOD_WORLDSEED` | Generation seed | `Docker` |

**Generation options only affect new worlds.** Changing the seed, evil, size, or difficulty does not convert an existing world. Choose an unused name to generate a different world.

For explicit Corruption or Crimson generation, use a name of at most 26 characters and a seed of at most 39 characters. Special seeds and mods can alter generation or produce both evils.

## Journey permissions

`TMOD_JOURNEY_*` settings control who can use individual Journey powers: `0` locked, `1` host only, `2` everyone. They apply to Journey worlds and do not convert other worlds to Journey. See [Configuration](Configuration).

On **Worlds**, use **Server Journey defaults** for shared permissions. A confirmed Journey world also offers **Set Journey permissions**: inherit the server defaults, or enable **Override server defaults for this world** and save its own values. Journey controls are hidden for non-Journey or unrecognized world types; the defaults control appears when a confirmed Journey world is available. Environment-managed permissions are read-only here.

[![Journey permissions dialog with per-world override and save or review-and-apply controls](images/dashboard-journey.png)](images/dashboard-journey.png)

*Save permissions for a later start, or review and apply them through the restart flow. This dialog is from the September 16 local preview.*

Existing global permissions seed the initial server defaults. **Save permissions** does not change the running game; permissions take effect when the world next starts. **Review & apply** stages the selected world and opens the restart confirmation. Overrides survive world switches and container restarts.

## Save a playthrough

A playthrough stores a saved-world selection together with its world-generation settings, Journey permissions, and mod selection.

1. Save your intended world and Journey changes on Worlds and mod changes in Workshop, or choose to capture the running selection.
2. Open **Playthroughs**, choose the saved world and selection source, and give the playthrough a name.
3. To return to it later, load it into the draft, review, and apply.

Loading requires web-managed settings and is unavailable when using a custom server configuration file. The selected saved world must still be available.

Applying a playthrough with different Journey permissions records that snapshot as the selected world's override; server defaults remain unchanged.

Playthroughs do not archive world files or pin downloaded mod versions. A [mod profile](Mods-and-Workshop#mod-profiles) saves a mod selection and, in 3.8.0, optional configuration-file snapshots. Playthroughs do not capture those config snapshots; save and load them through Mod profiles when needed. Keep [backups](Backups-and-Recovery) before changing the mods used by a world.
