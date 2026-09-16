# Networking and access

## Game connections

| Setting | Default | Purpose |
| --- | --- | --- |
| `TMOD_HOST_PORT` | `7777` | Port players use on the Docker host |
| `TMOD_PORT` | `7777` | Game listener inside the container |

Compose maps the host port to the internal port using TCP. For internet connections, forward the host port on the router and allow it through the host firewall. Players connect to the Docker host's reachable address, not the container's internal address.

`TMOD_UPNP=1` requests automatic router mapping but does not replace Docker port publishing or host firewall configuration.

## Private dashboard access

The supplied Compose file publishes the admin port on the Docker host for LAN access. Open `http://SERVER-IP:8080` from another LAN computer, or [http://localhost:8080](http://localhost:8080) on the Docker host. Allow the chosen dashboard port through the host firewall for the intended clients.

Since 3.1.0, HTTP is accepted from RFC 1918 client addresses (`10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`) and loopback. Other source addresses require HTTPS on every request. This does not include every VPN address range or IPv6 private range.

Leave `TMOD_WEB_ORIGIN` empty when browsing to a literal server IP or `localhost`; the browser port is handled automatically. For a DNS hostname, set the exact origin, such as `http://terraria.example.lan:8080`, and recreate the container. Setup-code authentication, admin-token authentication, and same-origin checks still apply.

### Optional localhost-only access

To restrict the host listener to loopback, replace the dashboard port mapping in Compose with:

```yaml
- "127.0.0.1:${TMOD_WEB_HOST_PORT:-8080}:8080/tcp"
```

For a remote host with SSH access, run this on your own computer, replacing `your-server` with your SSH destination:

```bash
ssh -L 8080:127.0.0.1:8080 your-server
```

Keep that connection open and browse to the same localhost URL. Leave `TMOD_WEB_ORIGIN` empty for automatic localhost/port handling, or ensure an explicitly configured origin matches the browser URL.

### HTTPS reverse proxy

Set `TMOD_WEB_ORIGIN` to the exact HTTPS browser origin, including any non-default port. Set `TMOD_WEB_TRUSTED_PROXY` to the single proxy IP as seen by the container. The proxy must preserve the browser's `Host` header, overwrite `X-Forwarded-For` with one original client IP, and set `X-Forwarded-Proto` to `https` for HTTPS requests. Wildcards and multi-hop forwarded-address chains are not supported. Forwarded headers from an untrusted peer are rejected.

Keep the backend reachable only by the intended proxy or local clients. A proxy in another container needs an explicitly configured network path to the dashboard; its own localhost is not the Docker host. Recreate the container after changing these settings.

## Change the dashboard port

For access on port 8081, set:

```dotenv
TMOD_WEB_HOST_PORT=8081
TMOD_WEB_ORIGIN=
```

Then run `docker compose up -d` and open the server IP or localhost on port 8081. The container's dashboard listener remains port 8080. If you explicitly configured an origin, update its port to match the browser URL.

## Multiple servers

Use a separate deployment directory and Compose project for each server, with its own `.env`, `data`, and `backups`. Choose distinct host game and dashboard ports.

A second deployment can use:

```dotenv
TMOD_HOST_PORT=7778
TMOD_PORT=7777
TMOD_WEB_HOST_PORT=8081
TMOD_WEB_ORIGIN=
```

Players join that server on port 7778. Internal game ports can be reused by separate containers. Never point both servers at the same live data directory.
