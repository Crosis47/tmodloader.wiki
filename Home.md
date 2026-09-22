# tModLoader Dedicated Server Container

Run a modded Terraria server in Docker and manage worlds, Workshop mods, players, and backups from your browser.

This wiki documents [Crosis47/tmodloader](https://github.com/Crosis47/tmodloader), an independently maintained container project. It is not the upstream tModLoader development wiki and is not affiliated with Re-Logic or the tModLoader team.

## Start here

1. [Install and start your server](Getting-Started).
2. [Complete dashboard setup](Web-Dashboard).
3. [Create a world](Worlds-and-Playthroughs) and [choose mods](Mods-and-Workshop).
4. [Set up backups](Backups-and-Recovery) before inviting players.

## Guides

### Dashboard gallery

Overview, Worlds, Backups, and Workshop screenshots were refreshed from the README gallery on September 17, 2026. They show the 3.2.0 interface with demonstration server data; Workshop uses real public Steam titles and artwork in an illustrative results list. Dialog screenshots are from the September 16 local preview, whose older version label and server values are examples. These captures predate the 3.3–3.4 update and editing controls described below. Select an image to view full size.

| Server overview | World management | Backups and recovery |
| :---: | :---: | :---: |
| [![Server overview](images/dashboard-overview.png)](images/dashboard-overview.png) | [![World management](images/dashboard-worlds.png)](images/dashboard-worlds.png) | [![Backups and recovery](images/dashboard-backups.png)](images/dashboard-backups.png) |
| [Dashboard guide](Web-Dashboard) | [Worlds guide](Worlds-and-Playthroughs) | [Backup and recovery guide](Backups-and-Recovery) |

| New World dialog | Journey permissions | Restore review |
| :---: | :---: | :---: |
| [![New World creation dialog](images/dashboard-new-world.png)](images/dashboard-new-world.png) | [![Per-world Journey permissions](images/dashboard-journey.png)](images/dashboard-journey.png) | [![Backup restore review dialog](images/dashboard-restore-review.png)](images/dashboard-restore-review.png) |
| [Generation options](Worlds-and-Playthroughs#generation-options) | [Journey permissions](Worlds-and-Playthroughs#journey-permissions) | [Restore guide](Backups-and-Recovery#restore-through-the-dashboard) |

| Steam Workshop |
| :---: |
| [![Workshop search with Calamity Mod, Magic Storage, and Recipe Browser cards](images/dashboard-workshop.png)](images/dashboard-workshop.png) |
| [Mods and Workshop guide](Mods-and-Workshop) |

### Browse the wiki

| Guide | What you will find |
| --- | --- |
| [Getting started](Getting-Started) | Docker deployment, first-run setup, and joining |
| [Configuration](Configuration) | Environment settings, web mode, and defaults |
| [Web dashboard](Web-Dashboard) | Admin access, staged changes, players, and console |
| [Worlds and playthroughs](Worlds-and-Playthroughs) | World creation, switching, and saved selections |
| [Mods and Workshop](Mods-and-Workshop) | IDs, collections, search, caching, and profiles |
| [Backups and recovery](Backups-and-Recovery) | Scheduling, verification, restore, and recovery |
| [Networking and access](Networking-and-Access) | Game ports, remote dashboard access, and multiple servers |
| [Updates and storage](Updates-and-Storage) | Persistent data, image updates, and rollback preparation |
| [Troubleshooting](Troubleshooting) | Symptoms, diagnostics, and next steps |

## Documentation scope

These pages cover the published **3.4.0** release and changes in **3.4.1 source**, checked against local commit `61f923c` and upstream `e316f0f` on September 22, 2026. The latest published stable release at this check was 3.4.0; features marked 3.4.1 require an image containing that release. This includes the current publishing policy: `latest` follows stable builds and `preview` follows preview builds; the `stable` image tag is no longer updated. The WebUI is enabled by default, and the supplied `.env.example` selects browser-managed settings (`TMOD_CONFIG_SOURCE=web`). Compose publishes the dashboard for direct LAN access. First startup without an existing admin credential waits for dashboard setup; set `TMOD_WEB_ENABLED=0` for unattended game-only startup.

Upgrading an existing deployment? Read [Upgrading existing deployments](Updates-and-Storage#upgrading-existing-deployments) and [Image tags and channels](Updates-and-Storage#image-tags-and-channels). Images and GitHub Releases use matching container-version tags. See the [3.4.0 release](https://github.com/Crosis47/tmodloader/releases/tag/3.4.0) for changes and the bundled tModLoader version.

Recent releases add [startup runtime updates and checkpoint recovery](Updates-and-Storage#startup-runtime-updates), [mod configuration editing and Workshop dependency checks](Mods-and-Workshop), confirmed deletion of unused worlds, and cancellation of saved drafts. Version 3.4.1 source adds a separate container-update notice at dashboard login. Container updates still require pulling an image and recreating the container.

Supported container architectures are Linux AMD64 and ARM64. Players need compatible tModLoader versions and mods. Container versions and bundled tModLoader versions are separate; see [Updates and storage](Updates-and-Storage).

[Source code](https://github.com/Crosis47/tmodloader) Â· [Container images](https://github.com/Crosis47/tmodloader/pkgs/container/tmodloader) Â· [Docker Hub](https://hub.docker.com/r/crosis47/tmodloader) Â· [Releases](https://github.com/Crosis47/tmodloader/releases) Â· [Report an issue](https://github.com/Crosis47/tmodloader/issues)
