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
  -p 443:443/tcp -p 443:443/udp \
  -v ${PWD}:/data \
  ghcr.io/alaydriem/bedrock-voice-chat/server:<version>
```

Mount your `config.hcl` and TLS certificates into `/data`. The configuration file is identical across deployment styles.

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

Values can be pulled from the environment with `${env.VAR}` anywhere in the file:

```hcl
minecraft {
    access_token = "${env.BVC_ACCESS_TOKEN}"
}
```

A referenced variable that is unset is a **hard startup error**, not an empty string — a missing secret fails loudly instead of booting an unsecured server.

### `server` block

| Key | Default | Description |
|---|---|---|
| `listen` | `::` | Bind address. The IPv6 wildcard also serves IPv4 peers. |
| `port` | `443` | HTTP/REST + login endpoint. |
| `quic_port` | `443` | UDP/QUIC voice transport. |
| `advertised_quic_ports` | `[]` | Extra public UDP ports clients should try, in preference order. Empty means "only `quic_port`". Use when a proxy fronts the server on a different port. |
| `assets_path` | `./assets` | Static asset directory served by the API. |

> **Windows caveat.** The default `::` gives QUIC a dual-stack socket everywhere, but Rocket's HTTP listener cannot be dual-stack on Windows — so on Windows the HTTP listener falls back to `0.0.0.0` automatically and logs that it did. IPv6 HTTP is unavailable on that platform; IPv4 clients are unaffected. On Linux this depends on `net.ipv6.bindv6only`, which defaults to `0` (dual-stack).

### `server.tls` block

| Key | Default | Description |
|---|---|---|
| `certificate` | — | Path to fullchain PEM (TLS for HTTP/QUIC). Required. |
| `key` | — | Path to private key PEM. Required. |
| `names` | `["localhost"]` | SAN hostnames clients use to reach the server. |
| `ips` | `["127.0.0.1"]` | SAN IPs clients use to reach the server. |
| `certs_path` | `./certificates` | Directory holding the mTLS CA (`ca.crt`) used to authenticate clients. |
| `so_reuse_port` | `false` | Enable `SO_REUSEPORT` on the QUIC socket (Linux). |
| `acme` | — | Optional ACME DNS-01 block. See below. Mutually exclusive with `certificate`/`key`. |

## Automatic TLS (ACME DNS-01)

Rather than managing PEM files yourself, BVC can obtain and renew its own certificate over ACME using a DNS-01 challenge. Because the challenge is DNS-based, **port 80 does not need to be open** and the certificate can cover a host that isn't reachable over HTTP.

Set `server.tls.acme` **instead of** `certificate` and `key` — the server refuses to start if both are configured.

### Cloudflare

```hcl
tls {
    names = ["voice.example.com"]

    acme {
        email     = "you@example.com"
        provider  = "cloudflare"
        api_token = "${env.CF_API_TOKEN}"
    }
}
```

The token must be zone-scoped with DNS edit permission.

### acme-dns

```hcl
tls {
    names = ["voice.example.com"]

    acme {
        email      = "you@example.com"
        provider   = "acme-dns"
        server_url = "https://auth.acme-dns.io"
        username   = "${env.ACME_DNS_USERNAME}"
        password   = "${env.ACME_DNS_PASSWORD}"
        subdomain  = "${env.ACME_DNS_SUBDOMAIN}"
    }
}
```

### `server.tls.acme` keys

| Key | Default | Description |
|---|---|---|
| `email` | — | ACME account contact. **Required.** |
| `provider` | — | `cloudflare` or `acme-dns`. **Required.** |
| `api_token` | — | Cloudflare only. Zone-scoped token with DNS edit permission. |
| `server_url` | — | acme-dns only. |
| `username` / `password` / `subdomain` | — | acme-dns only. All three required. |
| `directory` | Let's Encrypt production | ACME directory URL. Point at the staging directory while testing to avoid rate limits. |
| `domains` | DNS entries of `tls.names` | Explicit certificate domain list. IP entries in `tls.names` are skipped — they cannot appear on an ACME certificate. |

Missing provider-specific fields are caught at startup with a message naming exactly what's absent, rather than failing at first renewal.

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

### `server.cors` block (optional)

| Key | Default | Description |
|---|---|---|
| `allowed_origins` | `[]` | Permitted CORS origins. Empty allows all — harmless for the native mTLS client. |
| `allow_credentials` | `true` | Send `Access-Control-Allow-Credentials`. |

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
| `name` | — | Stable registry record name, assigned at provisioning. **Required.** |
| `backend` | — | Backend address Meridian routes to. **Required.** |
| `host` | — | Public hostname advertised to clients. Optional. |

> `name` must be stable across restarts. Generating one at runtime leaves an orphaned registry entry on every restart, and nothing reclaims it.

### `database` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `scheme` | `sqlite3` | `sqlite` / `sqlite3` / `mysql` / `postgres` / `postgresql`. |
| `database` | `./bvc.sqlite3` | SQLite path, or database name for MySQL/Postgres. |
| `host` / `port` / `username` / `password` | — | MySQL and Postgres only. Port defaults to 3306 (MySQL) or 5432 (Postgres). |
| `ssl_mode` | — | `disable` / `prefer` / `require` / `verify-ca` / `verify-full`. MySQL and Postgres only. |
| `ssl_root_cert` | — | CA certificate used to verify the database server. |
| `ssl_cert` / `ssl_key` | — | Client certificate and key for database mTLS. Must be set together. |

Database TLS is validated at startup rather than silently degrading:

- Setting any `ssl_*` path without `ssl_mode` is an error — sqlx would otherwise default to opportunistic TLS and quietly fall back to plaintext.
- Setting `ssl_root_cert` with a mode weaker than `verify-ca` is an error, because the pinned CA would never be checked.
- `ssl_cert` and `ssl_key` must be supplied together, and every referenced file must exist.
- Any `ssl_*` option on a SQLite scheme is an error.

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
| `servers` | `[]` | Curated server list advertised to clients. See below. |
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

#### Curated server list

```hcl
bedrock {
    servers = [
        {
            name             = "My SMP"
            host             = "play.example.com"
            port             = 19132
            protocol_version = 1001
        }
    ]
}
```

`protocol_version` is optional; omitting it means "mirror whatever the real backend advertises".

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

or set `BVC_TELEMETRY=false`.

Separately, `/metrics` always serves Prometheus-format metrics for your own monitoring, and `/api/liveness`, `/api/readiness` and `/api/ping` are available as container health checks. Those are local to your deployment and unaffected by the `telemetry` flag.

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

## Environment Overrides

Every variable below overrides the corresponding config value. Precedence is **environment > config file > default**. An unset or empty variable never overrides anything, so `FOO=` in a compose file will not blank out a configured value. A malformed value is a hard startup error.

This makes the server fully configurable without a config file — useful for Docker and Kubernetes. If `config.hcl` is absent, BVC starts from defaults plus the environment.

### Server

| Variable | Effect |
|---|---|
| `BVC_SERVER` | If `host:port`, overrides `server.listen` + `server.port`. URL forms (`https://...`) are ignored here and consumed by client commands instead. |
| `BVC_QUIC_PORT` | `server.quic_port`. |
| `BVC_ADVERTISED_QUIC_PORTS` | `server.advertised_quic_ports`. Comma-separated. |
| `BVC_ACCESS_TOKEN` | `server.minecraft.access_token`. |
| `BVC_TELEMETRY` | `server.features.telemetry`. `true` or `false`. |

### TLS

| Variable | Effect |
|---|---|
| `BVC_TLS_CERTIFICATE` | `server.tls.certificate`. |
| `BVC_TLS_KEY` | `server.tls.key`. |
| `BVC_TLS_CERTS_PATH` | `server.tls.certs_path`. |
| `BVC_TLS_NAMES` | `server.tls.names`. Comma-separated. |
| `BVC_TLS_IPS` | `server.tls.ips`. Comma-separated. |

### ACME

Setting any of these materialises the `acme` block. `BVC_ACME_EMAIL` and `BVC_ACME_PROVIDER` are both required when the block doesn't already exist in the config file.

| Variable | Effect |
|---|---|
| `BVC_ACME_EMAIL` | Account contact. |
| `BVC_ACME_PROVIDER` | `cloudflare` or `acme-dns`. |
| `BVC_ACME_API_TOKEN` | Cloudflare token. |
| `BVC_ACME_DIRECTORY` | ACME directory URL. |
| `BVC_ACME_DOMAINS` | Certificate domains. Comma-separated. |
| `BVC_ACME_DNS_URL` | acme-dns server URL. |
| `BVC_ACME_DNS_USERNAME` | acme-dns username. |
| `BVC_ACME_DNS_PASSWORD` | acme-dns password. |
| `BVC_ACME_DNS_SUBDOMAIN` | acme-dns delegated subdomain. |

### Database

| Variable | Effect |
|---|---|
| `BVC_DATABASE_SCHEME` | `database.scheme`. |
| `BVC_DATABASE_DATABASE` | `database.database`. |
| `BVC_DATABASE_HOST` | `database.host`. |
| `BVC_DATABASE_PORT` | `database.port`. |
| `BVC_DATABASE_USERNAME` | `database.username`. |
| `BVC_DATABASE_PASSWORD` | `database.password`. |
| `BVC_DATABASE_SSL_MODE` | `database.ssl_mode`. |
| `BVC_DATABASE_SSL_ROOT_CERT` | `database.ssl_root_cert`. |
| `BVC_DATABASE_SSL_CERT` | `database.ssl_cert`. |
| `BVC_DATABASE_SSL_KEY` | `database.ssl_key`. |

### Bedrock relay

| Variable | Effect |
|---|---|
| `BVC_BEDROCK_ENABLED` | `server.bedrock.enabled`. |
| `BVC_BEDROCK_TRANSFER_PORT` | `server.bedrock.transfer_port`. |
| `BVC_BEDROCK_SERVERS` | Replaces the curated list. Comma-separated `Name@host[:port][@protocol]` entries, e.g. `My SMP@play.example.com:19132@1001`. Hostnames only — an IPv6 literal's colons parse as a port. |

### Meridian

Setting any of these materialises the `meridian` block, in which case `URL`, `API_KEY`, `INSTANCE_ID`, `NAME` and `BACKEND` are all required.

| Variable | Effect |
|---|---|
| `BVC_MERIDIAN_URL` | `server.meridian.url`. |
| `BVC_MERIDIAN_API_KEY` | `server.meridian.api_key`. |
| `BVC_MERIDIAN_INSTANCE_ID` | `server.meridian.instance_id`. |
| `BVC_MERIDIAN_NAME` | `server.meridian.name`. |
| `BVC_MERIDIAN_HOST` | `server.meridian.host`. |
| `BVC_MERIDIAN_BACKEND` | `server.meridian.backend`. |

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
