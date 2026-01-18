For cross-platform servers, Bedrock Voice Chat also supports server-side positioning data to be relayed from Java servers.

BVC should work with any Java servers running Fabric (with more support for other launchers coming soon). Game servers that utilize Geyser or similar tools can take advantage of BVC as well.

### Modrinth

The java server companion fabric mod is available on Modrinth for convenience.

Be sure to configure `config/bedrock-voice-chat.json` as well before starting your server

```
{
    "bvcServer": "https://your-bvc-server-fqdn.tld",
    "accessToken": "<REPLACE_WITH_YOUR_ACCESS_TOKEN>",
    "minimumPlayers": 2
}
```

# Fabric Servers

### Manual Installation
Manual installation is done as follows

1. Download and add [fabric-api](https://modrinth.com/mod/fabric-api?version=1.21.11) to your server's `mods` folder.
2. Download and add bedrock-voice-chat.jar to your server's `mods` folder
3. Create `config/bedrock-voice-chat.json` and populate it with your configuration values:

```
{
    "bvcServer": "https://your-bvc-server-fqdn.tld",
    "accessToken": "<REPLACE_WITH_YOUR_ACCESS_TOKEN>",
    "minimumPlayers": 2
}
```

4. Start your Java server normally

# PaperMC Server

1. Install the papermc plugin to your `plugins` directory
2. Create `plugins/BedrockVoiceChat` directory
3. Add the following to `plugins/BedrockVoiceChat/config.yaml`:

```yaml
bvc-server: "https://your-bvc-server-fqdn.tld"
access-token: "<REPLACE_WITH_YOUR_ACCESS_TOKEN>"
minimum-players: 2
```

# Geyser
BVC should run on Geyser servers running a supported launcher such as Fabric. Configure your Java mod as you would normally, then have clients connect to your BVC server instance. Clients should be able to hear each other normally.

Please report any issues with Java mods as Github issues