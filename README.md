# caddy-cloudflare-redis

An unofficial container image of [Caddy](https://github.com/caddyserver/caddy),
the web server with automatic HTTPS, with the
[Cloudflare DNS](https://github.com/caddy-dns/cloudflare) and
[Redis storage](https://github.com/pberkel/caddy-storage-redis) plugins included.
The storage plugin also works with [Valkey](https://github.com/valkey-io/valkey);
see the [Caddy documentation](https://caddyserver.com/docs/) for configuration.

Use this image as a standalone reverse proxy or as a service in an existing
Compose project. The plugins are installed, not enabled: you do not need
Cloudflare, Valkey or Redis to run the image, and no Valkey or Redis server is
bundled.

The image is published to GHCR for `linux/amd64` and `linux/arm64`, runs as
`65532:65532`, and supports a read-only root filesystem with all capabilities
dropped. See [versions and build choices](#versions-and-build-choices).

## Quick start

You need Docker with Compose 2.24 or newer and free host ports 80 and 443. Start
in a new directory:

```sh
mkdir caddy-proxy
cd caddy-proxy
curl -fLO https://raw.githubusercontent.com/baujahr/caddy-cloudflare-redis/main/compose.yml
docker compose up -d
curl http://localhost/
```

You should see the built-in "Caddy is running" page. This is only an HTTP smoke
test: the [default Caddyfile](default/Caddyfile) configures no real site, HTTPS,
Cloudflare or storage, even though Compose publishes ports 80 and 443.

The supplied [compose.yml](compose.yml) is a standalone deployment with fixed
container and volume names; run one per host unless you change those names and
conflicting ports. For an existing project, add a Caddy service to that project's
Compose file instead, and put local changes in `compose.override.yml`, which
Compose merges automatically and git ignores.

## Proxy existing containers

Caddy reaches other containers over a Docker network they share. Separate
Compose projects do not share their default networks, so create one shared
network once:

```sh
docker network create caddy
```

In the quick-start directory, create `compose.override.yml` to mount your own
Caddyfile and attach Caddy to that network:

```yaml
services:
  caddy:
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
    networks:
      - caddy

networks:
  caddy:
    external: true
```

In each application's own `compose.yml`, attach the service Caddy should reach
to the same network, keeping `default` so it retains access to its own services:

```yaml
services:
  my-app:
    # ...your existing image, volumes and environment...
    container_name: my-app
    networks:
      - default
      - caddy

networks:
  caddy:
    external: true
```

Run `docker compose up -d` in that application's directory. A unique
`container_name` gives Caddy a stable name; generic service names such as `app`,
`web` or `server` can collide on a shared network.

Back in the quick-start directory, create `Caddyfile`:

```caddyfile
:80 {
	reverse_proxy my-app:8080
}
```

Use the container name and the port the application listens on inside its
container: for a mapping such as `3000:8080`, that is `8080`. Once proxied, the
application no longer needs its own published host port. Recreate Caddy with
`docker compose up -d` to load the override, then validate and reload it as
shown in [Everyday commands](#everyday-commands); `curl http://localhost/`
should now show the application.

Other upstreams:

- **Same Compose project as Caddy:** use the service name.
- **On the Docker host:** use `reverse_proxy host.docker.internal:8080` and, on
  Linux, add `extra_hosts: ["host.docker.internal:host-gateway"]` to the Caddy
  service; the application must listen on an address reachable from Docker, not
  only `127.0.0.1`.
- **`localhost`:** inside Caddy's container this means Caddy itself, not your
  host or a neighbouring container.

Do not attach databases or other private services to the `caddy` network.
Compose merges `compose.override.yml` with `compose.yml` rather than replacing
every setting: port mappings, for example, accumulate. See
[Compose merge rules](https://docs.docker.com/reference/compose-file/merge/).

## Cloudflare DNS and Valkey or Redis storage

You need a domain whose authoritative DNS is managed by Cloudflare and a
zone-scoped API token with `Zone.Zone:Read` and `Zone.DNS:Edit`. Use an API
token, not the global API key; see the
[provider's authentication instructions](https://github.com/caddy-dns/cloudflare/tree/v0.2.4#authenticating).

Create `.env` next to `compose.yml`; the supplied Compose file passes it to Caddy:

```dotenv
CLOUDFLARE_API_TOKEN=replace-with-your-zone-scoped-api-token
VALKEY_PASSWORD=replace-with-a-long-random-password
```

Replace the HTTP-only `Caddyfile` with your own site blocks, assuming the
`./Caddyfile` mount added in [Proxy existing containers](#proxy-existing-containers)
above. This enables Cloudflare DNS-01 challenges for every site and stores
certificates in Valkey or Redis. `valkey:6379` requires a reachable Valkey or
Redis server; the [Cloudflare Valkey example](examples/cloudflare-valkey/)
includes a bundled, protected one:

```caddyfile
{
	acme_dns cloudflare {env.CLOUDFLARE_API_TOKEN}
	storage redis {
		address valkey:6379
		password "{$VALKEY_PASSWORD}"
		key_prefix caddy
	}
}

app.example.com {
	reverse_proxy my-app:8080
}
```

`storage redis` is the plugin's name; it applies to Valkey too. Configure DNS so
clients resolve each hostname to an address from which they can reach Caddy.
DNS-01 does not require publicly exposing port 80, but it does not create a
route to a private or Tailscale-only server, and the token does not configure
Cloudflare proxying or Tunnels.

Certificate storage holds private keys and coordination locks, not HTTP caches;
protect and back it up. The plugin connects during startup, reload and
validation, so start the storage server first. A single Caddy instance does not
need shared storage, and switching does not migrate an existing local store.

For the complete runnable setup, including a password-protected Valkey server
with persistent storage on a private internal network, see
[examples/cloudflare-valkey/](examples/cloudflare-valkey/). For an existing
Valkey or Redis server, change `address` and configure credentials, networking
and TLS as appropriate (see the
[storage plugin documentation](https://github.com/pberkel/caddy-storage-redis/tree/v1.9.0#configuration)).

After changing `.env`, recreate Caddy with `docker compose up -d --force-recreate caddy`;
a reload alone does not refresh container environment variables.

## Everyday commands

Run these from the directory containing your deployment's Compose file:

```sh
# Validate before applying configuration changes.
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile

# Apply an edited Caddyfile without restarting the container.
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile

# Inspect startup, certificate and upstream errors.
docker compose logs --tail=100 caddy

# Pull an updated image and recreate services as needed.
docker compose pull
docker compose up -d
```

Never commit real tokens or passwords, and avoid sharing unredacted configuration
output or logs containing secrets.

## Versions and build choices

| Component | Version | Purpose |
|---|---|---|
| [Caddy](https://github.com/caddyserver/caddy) | `v2.11.9` | Web server and reverse proxy |
| [xcaddy](https://github.com/caddyserver/xcaddy) | `v0.4.7` | Build tool, not a runtime service |
| [caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare) | `v0.2.4` | Cloudflare DNS challenges for HTTPS certificates |
| [pberkel/caddy-storage-redis](https://github.com/pberkel/caddy-storage-redis) | `v1.9.0` | Certificate storage in Valkey or Redis |
| [quic-go](https://github.com/quic-go/quic-go) | `v0.64.1` | QUIC transport used by HTTP/3; explicitly overridden |

The [Dockerfile](Dockerfile) is the source of truth for these pins, the
base-image digests and the temporary transitive CVE `--replace` overrides for
Caddy v2.11.9. To check a pulled image, run `caddy version`,
`caddy list-modules --versions` or `caddy build-info` inside it.

### Why a newer quic-go?

HTTP/3 over Tailscale did not work in the maintainer's earlier setup, which
motivated using a newer quic-go than Caddy v2.11.9 selects; this is a personal
preference, not an upstream recommendation. The Dockerfile replaces it with
`v0.64.1`. quic-go `v0.65.0+` does not compile with Caddy `v2.11.9`, so Renovate
holds it below `0.65.0`. No special Tailscale configuration is enabled, and
HTTP/3 still depends on the client and UDP connectivity.

## Tags and updates

| Tag | Meaning |
|---|---|
| `latest` | Newest build; moves on each publishing build |
| `2.11.9-r12` | Caddy version plus workflow run number; a rerun of the same run can replace it |

Tags ending in `-amd64` or `-arm64` are single-architecture parts of a build; use
the tags above. For a fixed artifact, pin a manifest digest rather than relying
on a tag.

The image is rebuilt on pushes to `main` that touch `Dockerfile`, `default/` or
`.dockerignore`, or when the workflow is run by hand on `main`. Pull requests
that touch the image are built and tested on `amd64` and `arm64` without
publishing. Renovate updates dependencies and keeps base images pinned by digest
in `Dockerfile`. To update a host, run `docker compose pull && docker compose up -d`,
or use an image updater that follows `latest`.

## License

The files in this repo are [MIT](LICENSE) licensed. Caddy and the included
plugins keep their own licenses.
