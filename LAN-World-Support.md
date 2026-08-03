Bedrock Voice Chat does not support LAN worlds.

BVC needs a behavior pack running on the world host to relay player positions. A LAN world is hosted by the Minecraft game client, which cannot load server-side behavior packs — so there is nowhere to install the pack.

> Proxy Connect does intercept Bedrock's network protocol for Aternos and Realms, but that works because those are real servers you can upload a world — behavior pack included — to. A LAN world has no such upload path, so proxying alone would not give BVC the position data it needs.

_HOWEVER_, running Bedrock Dedicated Server is _trivial_. Simply download Bedrock Dedicated Server, and run it locally instead of a LAN world and you can run a fully supported Bedrock Voice Chat instance.

<!-- metadata
title: "Can I use Bedrock Voice Chat on LAN worlds?"
topic: lan
tags: rag
see_also:
  - label: "FAQ Discussion"
    url: "https://discord.com/channels/1158951318166183936/1466980955876098141"
  - label: "BVC Server Installation Guide"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/BVC-Server-Installation"
  - label: "Local and Locally Hosted Worlds"
    url: "https://github.com/Alaydriem/bedrock-voice-chat/wiki/Local-and-Self-Hosted-Worlds"
-->
