# Networking and access

## Game connections

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_HOST_PORT` | `7777` | Port players use on the Docker host |
| `TMOD_PORT` | `7777` | Game listener inside the container |

Compose maps the host port to the internal port using TCP. For internet connections, forward the host port on the router and allow it through the host firewall. Players connect to the Docker host's reachable address, not the container's internal address.

`TMOD_UPNP=1` requests automatic router mapping but does not replace Docker port publishing or host firewall configuration.

## Private dashboard access

The supplied Compose file binds the admin port to `127.0.0.1`. Open [http://localhost:8080](http://localhost:8080) on the Docker host.

For a remote host with SSH access, run this on your own computer, replacing `your-server` with your SSH destination:

```bash
ssh -L 8080:127.0.0.1:8080 your-server
```

Keep that connection open and browse to the same localhost URL. If using a different local browser port, set `TMOD_WEB_ORIGIN` to match that origin.

An HTTPS reverse proxy is another option. Set `TMOD_WEB_ORIGIN` to the exact browser origin, including scheme and any non-default port, and keep the backend private. A proxy in another container needs an explicitly configured network path to the dashboard; its own localhost is not the Docker host.

## Change the dashboard port

For local access on port 8081, set:

```dotenv
TMOD_WEB_HOST_PORT=8081
TMOD_WEB_ORIGIN=http://localhost:8081
```

Then run `docker compose up -d` and open the new URL. The container's dashboard listener remains port 8080.

## Multiple servers

Use a separate deployment directory and Compose project for each server, with its own `.env`, `data`, and `backups`. Choose distinct host game and dashboard ports.

A second deployment can use:

```dotenv
TMOD_HOST_PORT=7778
TMOD_PORT=7777
TMOD_WEB_HOST_PORT=8081
TMOD_WEB_ORIGIN=http://localhost:8081
```

Players join that server on port 7778. Internal game ports can be reused by separate containers. Never point both servers at the same live data directory.
