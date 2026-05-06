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
        code_login   = true   # enable one-time code redemption (/api/auth/code)
        openapi_docs = false  # serve /openapi at runtime
    }
}
```

### `server` block

| Key | Default | Description |
|---|---|---|
| `listen` | `0.0.0.0` | Bind address. |
| `port` | `443` | HTTP/REST + login endpoint. |
| `quic_port` | `443` | UDP/QUIC voice transport. |
| `assets_path` | `./assets` | Static asset directory served by the API. |

### `server.tls` block

| Key | Default | Description |
|---|---|---|
| `certificate` | — | Path to fullchain PEM (TLS for HTTP/QUIC). Required. |
| `key` | — | Path to private key PEM. Required. |
| `names` | `["localhost"]` | SAN hostnames clients use to reach the server. |
| `ips` | `["127.0.0.1"]` | SAN IPs clients use to reach the server. |
| `certs_path` | `./certificates` | Directory holding the mTLS CA (`ca.crt`) used to authenticate clients. |
| `so_reuse_port` | `false` | Enable `SO_REUSEPORT` on the QUIC socket (Linux). |

### `server.minecraft` block

| Key | Default | Description |
|---|---|---|
| `access_token` | — | Shared secret your game-server pack/mod sends as `X-MC-Access-Token`. **Required.** |
| `client_id` | `a17f9693-f01f-4d1d-ad12-1f179478375d` | Microsoft OAuth2 client ID. **Do not change** — this is the public BVC client all releases authenticate against. |

### `server.features` block

| Key | Default | Description |
|---|---|---|
| `code_login` | `false` | Enable `POST /api/auth/code` (one-time code login flow used by `bvc login`). |
| `openapi_docs` | `false` | Expose the OpenAPI spec/UI. |

### `server.meridian` block (optional)

Used only when registering with a Meridian load-balancer instance. Omit otherwise.

| Key | Default | Description |
|---|---|---|
| `url` | — | Meridian control-plane URL. |
| `api_key` | — | Meridian API key. |
| `instance_id` | — | This instance's numeric ID. |
| `host` | — | Public hostname advertised to clients (optional). |
| `backend` | — | Backend address Meridian routes to. |

### `database` block (top-level, optional)

| Key | Default | Description |
|---|---|---|
| `scheme` | `sqlite3` | `sqlite` / `sqlite3` / `mysql`. |
| `database` | `./bvc.sqlite3` | SQLite path or MySQL DB name. |
| `host` / `port` / `username` / `password` | — | MySQL only. |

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
| `spatial_audio.close_threshold` | `12.0` | Distance below which audio is at full volume. |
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

Sets server-wide defaults for the three permissions: `audio_upload`, `audio_delete`, `admin`. Per-player overrides are managed via the `permission allow|deny|clear|list` CLI subcommands.

## Environment Overrides

| Variable | Effect |
|---|---|
| `BVC_SERVER` | If `host:port`, overrides `server.listen` + `server.port`. URLs (`https://...`) are ignored here and consumed by client commands instead. |

## Microsoft OAuth2 Client ID

BVC ships with a single Microsoft OAuth2 client. **Use `a17f9693-f01f-4d1d-ad12-1f179478375d`** — overriding it will break login for all released clients.

<img width="1001" height="167" alt="OAuth permission scopes" src="https://github.com/user-attachments/assets/9e60b5ea-4902-4516-b23b-b8a0e2db2154" />

## Player Allowlist

BVC is deny-by-default. Players appear automatically once your game server relays them, but operators must whitelist explicitly:

```bash
bedrock-voice-chat-server user add --player <gamertag> --game minecraft|hytale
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
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Realms-and-Multiplayer-Worlds"
  - label: "Local and Locally Hosted Worlds"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Local-and-Self-Hosted-Worlds"
-->
