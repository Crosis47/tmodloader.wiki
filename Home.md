# tModLoader Dedicated Server Container

Run a modded Terraria server in Docker and manage worlds, Workshop mods, players, and backups from your browser.

This wiki documents [Crosis47/tmodloader](https://github.com/Crosis47/tmodloader), an independently maintained container project. It is not the upstream tModLoader development wiki and is not affiliated with Re-Logic or the tModLoader team.

[**Report a container issue**](https://github.com/Crosis47/tmodloader/issues/new/choose) — for installation, dashboard, backup, or container problems. Include the details listed in [Report a problem](Troubleshooting#report-a-problem).

## Start here

1. [Install and start your server](Getting-Started).
2. [Complete dashboard setup](Web-Dashboard).
3. [Create a world](Worlds-and-Playthroughs) and [choose mods](Mods-and-Workshop).
4. [Set up backups](Backups-and-Recovery) before inviting players.

## Guides

### Browse the wiki

| Guide | What you will find |
| --- | --- |
| [Getting started](Getting-Started) | Docker deployment, first-run setup, and joining |
| [Unraid](Unraid) | Community Applications setup, fixed internal ports, ownership, and updates |
| [TrueNAS](TrueNAS) | Community app defaults, storage, port modes, and catalog updates |
| [Configuration](Configuration) | Environment settings, web mode, and defaults |
| [Web dashboard](Web-Dashboard) | Admin access, staged changes, players, and console |
| [Worlds and playthroughs](Worlds-and-Playthroughs) | World creation, switching, and saved selections |
| [Mods and Workshop](Mods-and-Workshop) | IDs, collections, config editing, profiles, and config snapshots |
| [Backups and recovery](Backups-and-Recovery) | Scheduling, verification, restore, and recovery |
| [Networking and access](Networking-and-Access) | Game ports, remote dashboard access, and multiple servers |
| [Updates and storage](Updates-and-Storage) | Persistent data, image updates, and rollback preparation |
| [Troubleshooting](Troubleshooting) | Symptoms, diagnostics, and next steps |

<details>
<summary>Dashboard gallery</summary>

The editor, mod-profile, support-report, and release-highlight examples are copied from the source repository at the 3.8.0 release commit `ba370c7`; the editor and profile captures show a `vtest` label. Ten other dashboard screenshots—Overview, Worlds, Backups, Workshop, runtime updates, Players, Configuration, Scheduling, light theme, and container-update notice—remain 3.7.5 examples captured October 2, 2026, using demonstration data. Workshop uses real public Steam titles and artwork in an illustrative running selection. The container notice simulates an older installed version. New World, Journey, and restore-review dialogs remain September 16 preview examples. These images do not represent live server tests. Select an image to view full size.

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
| [![Workshop running selection with Calamity Mod, Magic Storage, and Recipe Browser cards](images/dashboard-workshop.png)](images/dashboard-workshop.png) |
| [Mods and Workshop guide](Mods-and-Workshop) |

| Runtime updates and recovery | Mod configuration editor | Container update notice |
| :---: | :---: | :---: |
| [![Runtime update status and checkpoint controls](images/dashboard-runtime-updates.png)](images/dashboard-runtime-updates.png) | [![Mod configuration editor with search, location filtering, review, and undo controls](images/dashboard-mod-configs.png)](images/dashboard-mod-configs.png) | [![Container update notice with release notes and deployment guidance](images/dashboard-container-update.png)](images/dashboard-container-update.png) |
| [Runtime update guide](Updates-and-Storage#startup-runtime-updates) | [Mod editor guide](Mods-and-Workshop#edit-mod-configuration-files) | [Update notices](Web-Dashboard#update-notices-and-recovery) |

| Mod profile configuration snapshots | Support report | Release highlights |
| :---: | :---: | :---: |
| [![Mod profile with selected configuration snapshots](images/dashboard-profile-configs.png)](images/dashboard-profile-configs.png) | [![Support report preview with example redacted errors](images/dashboard-support-report.png)](images/dashboard-support-report.png) | [![Release highlights for container 3.8.0](images/dashboard-whats-new.png)](images/dashboard-whats-new.png) |
| [Profile guide](Mods-and-Workshop#include-configuration-snapshots) | [Support report guide](Troubleshooting#preview-a-support-report) | [Release highlights](Web-Dashboard#release-highlights) |

| Player history | Server password |
| :---: | :---: |
| [![Player history with observed addresses and ban controls](images/dashboard-players.png)](images/dashboard-players.png) | [![Configuration server password controls](images/dashboard-password.png)](images/dashboard-password.png) |
| [Player history guide](Web-Dashboard#player-history-and-address-bans) | [Password guide](Configuration#change-the-game-password) |

| Maintenance scheduling | Light theme |
| :---: | :---: |
| [![Scheduling with daily backups, autosave, and weekly restarts](images/dashboard-scheduling.png)](images/dashboard-scheduling.png) | [![Overview with the Forest palette in light mode](images/dashboard-theme-light.png)](images/dashboard-theme-light.png) |
| [Scheduling guide](Configuration#scheduling) | [Appearance guide](Web-Dashboard#appearance) |

</details>

## Documentation scope

These pages document container version **3.8.0**, checked against released source `ba370c7` on October 17, 2026. This includes the current publishing policy: `latest` follows stable builds and `preview` follows preview builds; the `stable` image tag is no longer updated. The WebUI is enabled by default. Since 3.7.3, the template selects settings management from WebUI enablement and no longer requires `TMOD_CONFIG_SOURCE`; explicit env remains a monitoring-only option. Compose publishes the dashboard for direct LAN access. First startup without an existing admin credential waits for dashboard setup; set `TMOD_WEB_ENABLED=0` for unattended game-only startup.

See [install without the WebUI](Getting-Started#install-without-the-webui) and [required environment settings](Configuration#required-environment-variables-without-the-webui) for the settings precedence rules and a copyable setup. Screenshots retain their capture-version and test-data labels; the gallery includes 3.8.0 repository examples alongside older captures.

Upgrading an existing deployment? Read [Upgrading existing deployments](Updates-and-Storage#upgrading-existing-deployments) and [Image tags and channels](Updates-and-Storage#image-tags-and-channels). Images and GitHub Releases use matching container-version tags. See the [3.8.0 release](https://github.com/Crosis47/tmodloader/releases/tag/3.8.0) for changes and the default runtime channel. The game and native .NET runtime are downloaded into persistent storage on first startup.

Version 3.8.0 adds [config-file discovery, reviewed saves, per-file undo, and conflict recovery](Mods-and-Workshop#edit-mod-configuration-files), optional [configuration snapshots in mod profiles](Mods-and-Workshop#include-configuration-snapshots), [support reports](Troubleshooting#preview-a-support-report), dashboard help links, and [upgrade highlights](Web-Dashboard#release-highlights).

Versions 3.7.4–3.7.5 add [reverse-proxy service names and network aliases](Networking-and-Access#https-reverse-proxy), quieter sequential dashboard polling, and [mod configuration editing up to 4 MiB](Mods-and-Workshop#edit-mod-configuration-files). Routine player refreshes use tracked state; moderation and tracking fallback still query the game.

Versions 3.7.0–3.7.2 add [configurable dashboard ports and revised Compose game-port settings](Networking-and-Access), [container health checks](Troubleshooting#container-health), unhealthy-game restart controls, and upstream release-note links. They also fix the server TCP listener lifecycle and prevent stale Workshop messages or completed apply dialogs from interrupting later work.

Version 3.6.0 adds [maintenance schedules and restart controls](Configuration#scheduling), [dashboard themes](Web-Dashboard#appearance), and console log retention limits. Use `TMOD_MODS` for the combined Workshop selection; separate legacy download/enable controls have been removed.

Version 3.5.0 added [persistent player history and reviewed address bans](Web-Dashboard#player-history-and-address-bans), [server password changes](Configuration#change-the-game-password), and cards for the running Workshop selection.

Recent releases add [startup runtime updates and checkpoint recovery](Updates-and-Storage#startup-runtime-updates), [mod configuration editing and Workshop dependency checks](Mods-and-Workshop), confirmed deletion of unused worlds, and cancellation of saved drafts. Version 3.4.1 adds a separate container-update notice at dashboard login. Container updates still require pulling an image and recreating the container.

Supported container architectures are Linux AMD64 and ARM64. Players need compatible tModLoader versions and mods. Container versions and installed tModLoader versions are separate; see [Updates and storage](Updates-and-Storage).

[Source code](https://github.com/Crosis47/tmodloader) · [Container images](https://github.com/Crosis47/tmodloader/pkgs/container/tmodloader) · [Docker Hub](https://hub.docker.com/r/crosis47/tmodloader) · [Releases](https://github.com/Crosis47/tmodloader/releases) · [Report an issue](https://github.com/Crosis47/tmodloader/issues)
