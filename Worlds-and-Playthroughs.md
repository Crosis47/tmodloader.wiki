# Worlds and playthroughs

## Select or create a world

`TMOD_WORLDNAME` selects an existing world by name or creates a world if that name is missing. Do not include path separators in the name.

In web mode, open **Worlds**, review the saved-world inventory, and stage creation or switching. Review the draft and apply it to restart the game. In environment mode, update `.env` and run `docker compose up -d`.

[![Worlds page showing the saved-world list, new-world generation options, and saved draft controls](images/dashboard-worlds.png)](images/dashboard-worlds.png)

*The Worlds page groups saved worlds, creation options, and draft review in one place. This preview-server screenshot shows example values; select it to view full size.*

## Generation options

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

## Save a playthrough

A playthrough stores a saved-world selection together with its world-generation settings, Journey permissions, and mod selection.

1. Save your intended Configuration and Workshop changes, or choose to capture the running selection.
2. Open **Playthroughs**, choose the saved world and selection source, and give the playthrough a name.
3. To return to it later, load it into the draft, review, and apply.

Loading requires web-managed settings and is unavailable when using a custom server configuration file. The selected saved world must still be available.

Playthroughs do not archive world files or pin downloaded mod versions. A [mod profile](Mods-and-Workshop) saves only mod selections. Keep [backups](Backups-and-Recovery) before changing the mods used by a world.
