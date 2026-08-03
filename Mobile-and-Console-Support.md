Yes. There is no on-console BVC client, but console players use proximity voice chat by running the BVC mobile app on a phone or tablet alongside their console.

## Download the app

- **Android** — [Google Play](https://play.google.com/store/apps/details?id=com.alaydriem.bvc.client) (open beta)
- **iOS / iPadOS** — [TestFlight](https://testflight.apple.com/join/JSG7bVqC)

Sign into the app with the same Xbox account you play on. Your position comes from the game server, so the app knows where you are without the console doing anything.

## On a Bedrock Dedicated Server

Nothing console-specific is required. Join the server as usual and sign into the app.

## On Realms or Aternos

These need Proxy Connect or Realms Connect, and consoles cannot enter a custom server address. Instead you point the console's DNS at your BVC server, which answers for a featured-server hostname and redirects you.

**This requires the operator to enable BVC's DNS responder, which is off by default:**

```hcl
server {
    bedrock {
        dns {
            enabled = true
        }
    }
}
```

Full walkthroughs: [Bedrock Realms Support](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Bedrock-Realms-Support) · [Aternos Support](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Aternos-Support)

<!-- metadata
title: "Can I use Bedrock Voice Chat on Xbox, Playstation, and/or Nintendo Switch?"
topic: console
tags: rag
see_also:
  - label: "How to Download Bedrock Voice Chat"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/How-to-Download-Bedrock-Voice-Chat"
  - label: "FAQ Discussion"
    url: "https://discord.com/channels/1158951318166183936/1475677452289310770"
-->
