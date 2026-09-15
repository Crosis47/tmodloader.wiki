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

Screenshots from the project's preview server. Select an image to view full size; the guide links below each image explain the workflow. Displayed versions and server values are examples.

| Server overview | World management | Backups and recovery |
| :---: | :---: | :---: |
| [![Server overview](images/dashboard-overview.png)](images/dashboard-overview.png) | [![World management](images/dashboard-worlds.png)](images/dashboard-worlds.png) | [![Backups and recovery](images/dashboard-backups.png)](images/dashboard-backups.png) |
| [Dashboard guide](Web-Dashboard) | [Worlds guide](Worlds-and-Playthroughs) | [Backup and recovery guide](Backups-and-Recovery) |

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

These pages describe the project source reviewed on September 15, 2026 at commit `e38afa1`. The checkout identifies container version **2.2.0**, with the WebUI-enabled default and simplified Compose deployment listed under **Unreleased**. The setup guide explicitly enables the dashboard; do not assume every published image has the source checkout's defaults. Check the [changelog](https://github.com/Crosis47/tmodloader/blob/master/CHANGELOG.md) for your release.

Supported container architectures are Linux AMD64 and ARM64. Players need compatible tModLoader versions and mods. Container versions and bundled tModLoader versions are separate; see [Updates and storage](Updates-and-Storage).

[Source code](https://github.com/Crosis47/tmodloader) · [Container images](https://github.com/Crosis47/tmodloader/pkgs/container/tmodloader) · [Releases](https://github.com/Crosis47/tmodloader/releases) · [Report an issue](https://github.com/Crosis47/tmodloader/issues)
