Bedrock Voice Chat (BVC) requires a dedicated server component that coordinates audio, player state, and positioning data for all connected clients. It must run on a publicly reachable Linux or Windows host with a valid TLS certificate.

> If you'd rather not self-host, watch this space — managed BVC hosting is coming soon. For self-hosted deployments, partner with a system administrator (or our hosting program) to harden your installation.

## Promoted Hosting Providers

The following cloud hosting providers offer cost-effective Linux servers suitable for BVC. Referral links help support development:

- [DigitalOcean](https://m.do.co/c/15e066af535c) — $200 credit after $25 spend (~8 months free on a 4 GB / 2 vCPU droplet, plenty for small servers).
- [Hetzner](https://hetzner.cloud/?ref=StImwLqshuwn) — $25 signup credit, immediately usable.

## Recommended Sizing

BVC is **CPU-bound**. Scale CPU cores before memory. Start at 2 vCPUs for small servers and scale up.

## Docker Installation

```bash
docker run -d --restart=always \
  -p 443:443/tcp -p 443:443/udp -p 19132:19132/udp \
  -v ${PWD}:/data \
  ghcr.io/alaydriem/bedrock-voice-chat/server:<version>
```

Mount your `config.hcl` and TLS certificates into `/data`. The container reads `/data/config.hcl` and does not start without it. The configuration file is identical across deployment styles.

`19132/udp` is the Bedrock relay transfer port, which is on by default — publish it if your players use Proxy Connect or Realms Connect. Publish `53/udp` as well if you turn the DNS responder on for console players.

## Configuration Reference (`config.hcl`)

Minimal working example:

```hcl
server {
    port      = 443        # HTTP/REST port (default 443)
    quic_port = 443        # QUIC voice port (default 443)

    tls {
        names       = ["your.hostname.tld"]
        ips         = ["203.0.113.1"]
        certificate = "/etc/bvc/fullchain.pem"
        key         = "/etc/bvc/privkey.pem"
        certs_path  = "/etc/bvc/certificates"   # mTLS CA dir; ca.crt is auto-managed here
    }

    minecraft {
        # 32-char alphanumeric token shared with the BDS pack / Java mod
        access_token = "REPLACE_ME"
    }

    features {
        openapi_docs = false  # serve /openapi.json and /docs at runtime
        telemetry    = true   # anonymous usage metrics; see "Telemetry" below
    }
}
```

Every value has to be written out in the file. `${env.VAR}` interpolation is **not** available in 1.0.0-beta.20 — a `"${env.VAR}"` value reaches the server as that literal text, and the server starts with it. Put secrets in the file itself and restrict its permissions.

### `server` block

| Key | Default | Description |
|---|---|---|
| `listen` | `0.0.0.0` | Bind address. Defaults to the IPv4 wildcard in this release. |
| `port` | `443` | HTTP/REST + login endpoint. |
| `quic_port` | `443` | UDP/QUIC voice transport. |
| `assets_path` | `./assets` | Static asset directory served by the API. |

There is one QUIC port in this release. Clients dial `quic_port` and nothing else, so it has to be reachable over UDP.

### `server.tls` block

| Key | Default | Description |
|---|---|---|
| `certificate` | — | Path to fullchain PEM (TLS for HTTP/QUIC). Required. |
| `key` | — | Path to private key PEM. Required. |
| `names` | `["localhost"]` | SAN hostnames clients use to reach the server. |
| `ips` | `["127.0.0.1"]` | SAN IPs clients use to reach the server. |
| `certs_path` | `./certificates` | Directory holding the mTLS CA (`ca.crt`) used to authenticate clients. |
| `so_reuse_port` | `false` | Enable `SO_REUSEPORT` on the QUIC socket (Linux). |

## Obtaining a TLS certificate

BVC does not issue its own certificate in 1.0.0-beta.20. There is no `acme` block. Supply `certificate` and `key` yourself, from any publicly trusted CA — the client apps validate the chain the way a browser does, so a self-signed certificate is refused and there is no override.

Point `certificate` at a fullchain PEM, not the leaf alone. A leaf-only certificate validates on a machine that already has the intermediate cached and fails on a fresh phone, so it works when you test it and breaks for your players.

The usual arrangement is [certbot](https://certbot.eff.org/) with your DNS provider's plugin, on the same host, renewing on a timer. A DNS-01 plugin means port 80 never has to be open. Restart BVC after each renewal — the certificate is read once at startup.

> Automatic certificates over ACME DNS-01, with Cloudflare and acme-dns providers, arrive in the next release. Setting an `acme` block on 1.0.0-beta.20 does nothing: unknown configuration keys are dropped in silence, and the server then fails with `TLS certificate not found at path:` and an empty path, because `certificate` was never set.

### The mTLS certificate authority

BVC also runs its own certificate authority for client mTLS, in `certs_path` (default `./certificates`). It generates that CA on first start and issues every player a client certificate from it. You do not manage it, but you must **back it up**. In this release the CA exists nowhere else. Delete or replace `ca.crt` and every certificate ever issued becomes invalid at once — every player is signed out and has to redeem a new login code. Nothing fails at startup when this happens; it presents as a mass authentication outage with no obvious cause.

Back up `certs_path` alongside the database, and restore them together.

### `server.minecraft` block

| Key | Default | Description |
|---|---|---|
| `access_token` | — | Shared secret your game-server pack/mod sends as `X-MC-Access-Token`. **Required.** |
| `client_id` | `a17f9693-f01f-4d1d-ad12-1f179478375d` | Microsoft OAuth2 client ID. **Do not change** — this is the public BVC client all releases authenticate against. |

### `server.features` block

| Key | Default | Description |
|---|---|---|
| `openapi_docs` | `false` | Serve `/openapi.json` and the API browser at `/docs`. |
| `telemetry` | `true` | Anonymous usage metrics. See [Telemetry](#telemetry). |
| `relay` | — | Cross-server peering tuning. **Early access** — see [Cross-Server Peering](#cross-server-peering-early-access). |

> One-time code login (`POST /api/auth/code`, used by `bvc login`) is always enabled. Earlier releases gated it behind a `code_login` flag; that key no longer exists and is ignored if present.

CORS is not configurable in this release. The API allows every origin and sends `Access-Control-Allow-Credentials`, which is harmless for the native mTLS client. A `cors` block in `config.hcl` is ignored.

### `server.age` block (optional)

Sets the minimum age for your community. The client uses this to decide whether to present Age Signals (Android) or Declared Age Ranges (iOS) prompts.

| Key | Default | Description |
|---|---|---|
| `minimum` | `13` | Minimum age. `0` disables enforcement entirely. Any other value is clamped to 13–18. |

See [Age Signals & Declared Age Ranges](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Age-Signals-&-Declared-Age-Ranges) for what players and parents see.

### `server.meridian` block (optional)

Used only when registering with a Meridian load-balancer instance. Omit otherwise.

| Key | Default | Description |
|---|---|---|
| `url` | — | Meridian control-plane URL. **Required.** |
| `api_key` | — | Meridian API key. **Required.** |
| `instance_id` | — | This instance's ID (0–65535). Assigned at provisioning; must be unique. **Required.** |
| `backend` | — | Backend address Meridian routes to. **Required.** |
| `host` | — | Public hostname advertised to clients. Optional. |

### `database` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `scheme` | `sqlite3` | `sqlite`, `sqlite3`, or `mysql`. |
| `database` | `./bvc.sqlite3` | SQLite path, or database name for MySQL. |
| `host` / `port` / `username` / `password` | — | MySQL only. Port defaults to 3306. |

> **SQLite and MySQL only in this release.** Postgres is not supported, and an unrecognised `scheme` does not fail — it falls back to SQLite at the hardcoded path `/etc/bvc/bvc.sqlite3`, with nothing written to the log. A deployment configured for Postgres runs on an empty SQLite file instead, and nothing says so. Check the `Database:` line the server prints at startup. Postgres support arrives in the next release.

There is no database TLS configuration in this release. Reach a remote database over a private network or an SSH tunnel rather than over the public internet.

### `log` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `level` | `info` | `trace` / `debug` / `info` / `warn` / `error`. |
| `out` | `stdout` | Log destination. |

### `voice` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `datagram_send_capacity` | `1024` | Outbound QUIC datagram queue per connection. |
| `datagram_recv_capacity` | `1024` | Inbound QUIC datagram queue per connection. |
| `spatial_audio.broadcast_range` | `48.0` | Max distance (blocks) at which audio is relayed. |
| `spatial_audio.close_threshold` | `24.0` | Distance below which audio is at full volume. |
| `spatial_audio.falloff_distance` | `48.0` | Distance over which audio attenuates to silence. |
| `spatial_audio.steepen_start` | `38.0` | Distance where the falloff curve steepens. |
| `spatial_audio.deafen_distance` | `3.0` | Distance below which stereo panning is suppressed. |
| `spatial_audio.panning_start` | `8.0` | Distance at which stereo panning kicks in. |
| `spatial_audio.max_attenuation_db` | `40.0` | Max attenuation applied at `falloff_distance`. |

### `audio` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `file_path` | `./assets/audio` | Where uploaded audio clips are stored. |
| `max_concurrent_per_uuid` | `5` | Max simultaneous clips per player. |

### `permissions` block (top-level, optional)

```hcl
permissions {
    defaults = {
        audio_upload = true
        audio_delete = false
        admin        = false
    }
}
```

Sets server-wide defaults for the four permissions: `audio_upload`, `audio_delete`, `admin`, `peer_link`. Per-player overrides are managed via the `permission allow|deny|clear|list` CLI subcommands.

### `server.bedrock` block (optional)

Controls the Bedrock relay that powers **Proxy Connect** and **Realms Connect** — how BVC supports Aternos, Realms and other hosts where `@minecraft/server-net` is unavailable.

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Master switch for the relay. When off, `/api/config` advertises nothing for it. |
| `transfer_port` | `19132` | Port players point Minecraft at. |
| `transfer_target_port` | `19137` | Internal port the relay hands sessions off to. |
| `transfer_cache_ttl_secs` | `900` | How long a resolved transfer target is cached. |
| `proxy_event_freshness_threshold_secs` | `30` | Age beyond which a proxied position event is discarded. |
| `dns.enabled` | **`false`** | DNS responder used by consoles. See below. |
| `dns.port` | `53` | Port the DNS responder binds. |
| `dns.upstream` | `["1.1.1.1", "1.0.0.1"]` | Upstream resolvers for everything not overridden. |
| `dns.override_host` | `geo.hivebedrock.network` | Hostname redirected to this server. |
| `dns.rate_limit_per_sec` | `100` | Per-client query rate limit. |

#### Console support requires the DNS responder

Consoles cannot enter a custom server address, so they reach BVC by having their DNS point at your server, which answers for a featured-server hostname and redirects them. **`dns.enabled` defaults to `false`** — console players cannot connect until you turn it on:

```hcl
bedrock {
    dns {
        enabled = true
    }
}
```

Binding port 53 needs elevated privileges (or `CAP_NET_BIND_SERVICE` on Linux), and the port must be reachable from the console's network.

#### No curated server list in this release

`server.bedrock.servers` does not exist in 1.0.0-beta.20. A `servers` list in `config.hcl` is dropped in silence, and clients are advertised nothing for it. It arrives in the next release, where each entry also carries a required `addon_mode`.

## Telemetry

BVC collects anonymous operational metrics — connection counts, session lifecycle events and error rates. No gamertags, no message content, no audio, no position data.

It is **enabled by default**. To turn it off:

```hcl
server {
    features {
        telemetry = false
    }
}
```

There is no environment override for this in 1.0.0-beta.20. `BVC_TELEMETRY` is read by later releases only, so telemetry has to be turned off in the config file.

Separately, `/metrics` always serves Prometheus-format metrics for your own monitoring, and `/health/liveness`, `/health/readiness` and `/api/ping` are available as container health checks. Note the `/health` prefix on the first two — `/api/liveness` and `/api/readiness` are not routes and answer 404, which a container healthcheck reads as an unhealthy server. None of the three need authentication, and all three are local to your deployment and unaffected by the `telemetry` flag.

## Cross-Server Peering (Early Access)

> **Early access.** Peering is functional but still being hardened, and its configuration may change between releases. Not recommended for production communities yet.

Two BVC servers whose players share a realm can link so voice carries across both. Discovery is decentralised — servers announce themselves in-realm rather than through a central broker.

Peering is gated by the `peer_link` permission and tuned under `server.features.relay`:

| Key | Default | Description |
|---|---|---|
| `announce_interval_secs` | `60` | Seconds between self-announce cycles. |
| `orchestration_interval_secs` | `5` | Seconds between offer / idle-sweep / reconnect-grace cycles. |
| `idle_timeout_secs` | `300` | Seconds a peer link may sit idle before it is closed. |

The defaults suit production; the keys exist mainly so integration tests can shorten them.

## Environment Variables

`config.hcl` is **required** in 1.0.0-beta.20. The server exits with `Unable to read or parse configuration file.` when `-c` names a file it cannot read or parse, so there is no way to run from the environment alone. Under Docker and Kubernetes the file has to be mounted — as a bind mount, a ConfigMap or a Secret.

These are every variable the server reads. Anything else named `BVC_*` belongs to a later release and has no effect here.

| Variable | Effect |
|---|---|
| `BVC_SERVER` | `host:port` overrides `server.listen` and `server.port`. A URL form (`https://…`) is ignored here and consumed by the client commands instead. A value that does not parse is ignored rather than reported. |
| `BVC_RUNTIME_WORKER_THREADS` | Tokio worker thread count. Read only by a server running in-process over FFI, which is the Java mod's embedded mode. Defaults to the host's core count. |
| `BVC_RUNTIME_MAX_BLOCKING_THREADS` | Ceiling on the blocking pool. Embedded mode only. |

The CLI reads three of its own, covered on the [Command Line Interface](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Command-Line-Interface) page: `BVC_GAMERTAG`, `BVC_IDENTITY` and `BVC_IDENTITY_DIR`.

> A full set of `BVC_*` overrides for every configuration key — TLS, ACME, database, the Bedrock relay, Meridian — arrives in the next release, along with the ability to start with no config file at all. On 1.0.0-beta.20 those variables are read by nothing. Setting `BVC_ACCESS_TOKEN` or `BVC_TLS_CERTIFICATE` and omitting the config value leaves the server unconfigured, not configured from the environment.

## Microsoft OAuth2 Client ID

BVC ships with a single Microsoft OAuth2 client. **Use `a17f9693-f01f-4d1d-ad12-1f179478375d`** — overriding it will break login for all released clients.

<img width="1001" height="167" alt="OAuth permission scopes" src="https://github.com/user-attachments/assets/9e60b5ea-4902-4516-b23b-b8a0e2db2154" />

## Player Allowlist

BVC is deny-by-default. Players appear automatically once your game server relays them, but operators must whitelist explicitly:

```bash
bedrock-voice-chat-server user add --player <gamertag> --game minecraft
```

See the [Command Line Interface](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Command-Line-Interface) page for the full CLI reference (login codes, permission management, bootstrapping the first admin).

<!-- metadata
title: "BVC Server Installation Guide"
topic: server-installation
tags: rag
see_also:
  - label: "Command Line Interface"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Command-Line-Interface"
  - label: "Realms Support"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Bedrock-Realms-Support"
  - label: "Local and Locally Hosted Worlds"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Local-and-Self-Hosted-Worlds"
-->
