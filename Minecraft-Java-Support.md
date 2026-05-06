# Server Configuration

For cross-platform servers, Bedrock Voice Chat supports server-side positioning data to be relayed from Java servers.

BVC should work with any Java servers running Fabric or PaperMC (with more support for other launchers coming soon). Game servers that utilize Geyser or similar tools can take advantage of BVC as well.

## Server Modes

BVC supports two deployment modes:

**External Server Mode**: Connects to a separate BVC server instance running independently. This is recommended for production environments or when hosting multiple game servers, or if you have many players (15-20+)

**Embedded Server Mode**: Runs the BVC server directly within your game server plugin/mod. This is convenient for single-server setups and local development, and servers with only a few players on them.

---


# Installation via Modrinth

The Java mod is published on [Modrinth](https://modrinth.com/mod/bedrock-voice-chat) for both Fabric and PaperMC.

# Fabric Servers

### Manual Installation

1. Download and add [fabric-api](https://modrinth.com/mod/fabric-api?version=1.21.11) to your server's `mods` folder
2. Download and add `bedrock-voice-chat.jar` to your server's `mods` folder
3. Create `config/bedrock-voice-chat.json` with your configuration (see below)
4. Start your Java server normally

### Configuration

**External Server Mode:**

```json
{
  "bvc-server": "https://your-bvc-server-fqdn.tld",
  "access-token": "<REPLACE_WITH_YOUR_ACCESS_TOKEN>",
  "minimum-players": 1,
  "use-embedded-server": false
}
```

**Embedded Server Mode:**

```json
{
  "bvc-server": "https://your-server-address",
  "access-token": "<REPLACE_WITH_YOUR_ACCESS_TOKEN>",
  "minimum-players": 1,
  "use-embedded-server": true,
  "embedded-config": {
    "http-port": 443,
    "quic-port": 443,
    "broadcast-range": 32.0,
    "tls-certificate": "/path/to/certificate-chain.pem",
    "tls-key": "/path/to/private-key.pem",
    "tls-names": ["127.0.0.1", "your.server.ip.address", "your.domain.tld"],
    "tls-ips": ["127.0.0.1", "your.server.ip.address"],
    "log-level": "info",
    "allow-audio-upload": false,
    "allow-audio-delete": false
  }
}
```

---

# PaperMC Servers

### Installation

1. Download the PaperMC plugin
2. Add the plugin JAR to your server's `plugins` directory
3. Create the `plugins/BedrockVoiceChat` directory
4. Create `plugins/BedrockVoiceChat/config.yaml` with your configuration (see below)
5. Start/restart your server

### Configuration

**External Server Mode:**

```yaml
bvc-server: "https://your-bvc-server-fqdn.tld"
access-token: "<REPLACE_WITH_YOUR_ACCESS_TOKEN>"
minimum-players: 1
use-embedded-server: false
```

**Embedded Server Mode:**

```yaml
bvc-server: "https://your-server-address"
access-token: "<REPLACE_WITH_YOUR_ACCESS_TOKEN>"
minimum-players: 1
use-embedded-server: true

embedded:
  http-port: 443
  quic-port: 443
  broadcast-range: 32.0
  tls-certificate: "/path/to/certificate-chain.pem"
  tls-key: "/path/to/private-key.pem"
  tls-names:
    - 127.0.0.1
    - your.server.ip.address
    - your.domain.tld
  tls-ips:
    - 127.0.0.1
    - your.server.ip.address
  log-level: info
  allow-audio-upload: false
  allow-audio-delete: false
```

---

# Configuration Reference

All keys accept both `hyphen-case` and `camelCase`.

### Top-level keys (`ModConfig`)

| Key | Default | Description |
|---|---|---|
| `bvc-server` | — | URL of the BVC server. **Required in external mode.** |
| `access-token` | — | Shared secret matching `server.minecraft.access_token` on the BVC server. **Required in external mode.** |
| `minimum-players` | `1` | Position relays start once at least this many players are online. |
| `use-embedded-server` | `false` | If `true`, runs the BVC server inside the game-server JVM. |
| `embedded-config` | — | Required when `use-embedded-server: true`. |

### `embedded-config` keys (`EmbeddedConfig`)

| Key | Default | Description |
|---|---|---|
| `http-port` | `443` | HTTP/REST + login endpoint. |
| `quic-port` | `443` | UDP/QUIC voice transport. |
| `broadcast-range` | `32.0` | Max distance (blocks) at which audio is relayed. |
| `tls-certificate` | `""` | Path to fullchain TLS PEM signed by a trusted CA (e.g. Let's Encrypt). |
| `tls-key` | `""` | Path to TLS private key PEM. |
| `tls-names` | `["localhost", "127.0.0.1"]` | SAN hostnames clients use to reach the server. |
| `tls-ips` | `["127.0.0.1"]` | SAN IPs clients use to reach the server. |
| `log-level` | `"info"` | `trace` / `debug` / `info` / `warn` / `error`. |
| `assets-path` | — | Optional override for the assets directory. |
| `allow-audio-upload` | `false` | Permit clients with the `audio_upload` permission. |
| `allow-audio-delete` | `false` | Permit clients with the `audio_delete` permission. |

> Embedded mode uses two separate certificate systems:
> 1. **HTTPS TLS** — `tls-certificate` / `tls-key`, signed by a public CA so client apps trust it.
> 2. **QUIC mTLS CA** — auto-generated and stored in the mod's data directory (`config/bedrock-voice-chat/` on Fabric, `plugins/BedrockVoiceChat/` on Paper). You don't manage this one.

---

# Geyser Compatibility

BVC runs on Geyser servers using a supported launcher such as Fabric or PaperMC. Configure your Java mod/plugin as you would normally — Floodgate is auto-detected at runtime, so Bedrock players are matched to their raw Xbox gamertag with no extra config. See [Geyser Support](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Geyser-Support).

---

# Simple Voice Chat Integration

Currently Bedrock Voice Chat does not integrate with simple voice chat, however Java and Bedrock players can communicate across games using the plugins listed here, and the Bedrock Voice Chat apps.

# Support

Please report any issues with Java mods or plugins as [GitHub issues](https://github.com/your-repo/issues).

<!-- metadata
title: "Minecraft Java Server Support for BVC"
topic: java-server
tags: rag
-->
