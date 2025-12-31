For cross-platform servers, Bedrock Voice Chat also supports server-side positioning data to be relayed from Java servers that run fabric.

Installation is straightforward

1. Download and add [fabric-api](https://modrinth.com/mod/fabric-api?version=1.21.11) to your server's `mods` folder.
2. Download and add bedrock-voice-chat.jar to your server's `mods` folder
3. Create `config/bedrock-voice-chat.json` and populate it with your configuration values:

```
{
    "bvcServer": "https://your-bvc-server-fqdn.tld",
    "accessToken": "<REPLACE_WITH_YOUR_ACCESS_TOKEN>",
    "minimumPlayers": 1
}
```

4. Start your Java server normally