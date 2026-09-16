# Getting started

## Requirements

- Docker Engine with Compose, or Docker Desktop using Linux containers.
- A 64-bit AMD64 or ARM64 host environment.
- Writable storage and enough memory for your chosen world and mod pack.
- Compatible tModLoader clients for everyone joining.

## 1. Download the deployment files

Clone the project:

```bash
git clone https://github.com/Crosis47/tmodloader.git
cd tmodloader
```

Alternatively, download [docker-compose.yml](https://github.com/Crosis47/tmodloader/blob/master/docker-compose.yml) and [.env.example](https://github.com/Crosis47/tmodloader/blob/master/.env.example) into the same directory. Save the actual file contents.

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

In Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Run the following Docker commands from that directory.

## 2. Choose your settings

The dashboard is enabled by default. The supplied `.env.example` selects `web` so you can edit game settings in your browser.

For dashboard-managed settings, review these values in `.env`:

```dotenv
TMOD_WEB_ENABLED=1
TMOD_CONFIG_SOURCE=web
TMOD_WORLDNAME=Docker
TMOD_PASS=
```

Choose your world name and game password before starting. An empty `TMOD_PASS` means players do not need a game password. The dashboard admin token is a separate credential.

Environment values seed web settings on first boot. Later changes to saved web settings belong in the dashboard. See [Configuration](Configuration) for the full reference.

For environment-managed settings, use `TMOD_CONFIG_SOURCE=env`. For a server without the dashboard or its setup step, also set `TMOD_WEB_ENABLED=0`.

## 3. Start the container

```bash
docker compose pull
docker compose up -d
docker compose logs --tail=100 --follow tmodloader
```

With the dashboard enabled, game startup waits for initial admin setup:

1. Find the one-time setup code in the container logs.
2. Open `http://SERVER-IP:8080` from your LAN, replacing `SERVER-IP` with the Docker host's IP address, or [http://localhost:8080](http://localhost:8080) on the host itself.
3. Enter the setup code and choose an admin token: 8–256 ASCII characters, with no whitespace.
4. Confirm the token. The form shows validation and matching indicators; **Create token and start server** becomes available when all fields are ready. Submit, then save the token in your password manager.

The game starts automatically after setup. Initial mod downloads and world generation can take several minutes. `Ctrl+C` stops following logs without stopping the container.

An incorrect setup code produces a specific error; recheck the current container logs and retry. If the connection drops, follow the form's recovery guidance. For hostnames, HTTPS proxies, or SSH tunnels, see [Networking and access](Networking-and-Access).

## 4. Join the game

```bash
docker compose ps
```

Wait for a healthy server, then connect through tModLoader using the Docker host's address and port `7777`, or your configured `TMOD_HOST_PORT`. Internet players need the game TCP port allowed through the host firewall and forwarded by the router.

## 5. Protect your progress

Keep the `data` and `backups` directories. Scheduled backups are disabled initially. Follow [Backups and recovery](Backups-and-Recovery) to enable them and understand the brief game interruption.

If startup fails, begin with [Troubleshooting](Troubleshooting).
