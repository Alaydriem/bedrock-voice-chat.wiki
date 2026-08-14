Yes, starting with Bedrock Voice Chat 1.0.0-beta.15, Aternos, and similar hosting platforms where `@minecraft/server-net` cannot be enabled, are now supported target platforms.

## How does it Work?
Bedrock Voice Chat works with Aternos and similar hosting platforms through a combination of a custom mcaddon behavior pack for your server, and by directly intercepting and proxying Bedrock's internal network protocol. You Bedrock Voice Chat client will become your Minecraft Bedrock server, and relay all packets that arrive to it, through the client, which will enable Bedrock Voice Chat to facilitate player location data for speech, and jukebox events.

## Limitations
Due to the limitations of Minecraft Bedrock's addon system, Bedrock Voice Chat is _extremely_ constrained in options for how to facilitate connectivity to Aternos, Realms, and other services. Consequently, this has a few side effects all players should be aware of:

1. The mcaddon is locked to a specific version. Beta.13 for instance, only works with Bedrock 26.30.
2. Bedrock Voice Chat client only can support certain Minecraft Bedrock versions and network protocols. Every Minecraft Bedrock editions changes and breaks Bedrock's packet protocol. Mojang does not publish an accurate spec for their packet protocol, and doesn't guarantee the packet protocol will be delivered timely. The process to reverse engineer this is very timely, and as of such there is _zero support on day one_ for new Minecraft version. Manual work is required _each and every update_ to facilitate this.

The best way around these limitations is to:
- Support Bedrock Voice Chat on Patreon, or via a Youtube Membership. Patreons + Members get early access to working builds + packs they can install on their server, which means they will have support before everyone else does.
- OR run Bedrock Server directly, which doesn't require any of these work-arounds

The effort for supporting Aternos is best-effort, and future Minecraft updates _may break_ or eliminate the ability to support Bedrock Voice Chat entirely on these platforms.

## Installing Bedrock Voice Chat to Aternos

1. Install the Bedrock Voice Chat client from https://www.bedrockvoicechat.com#downloads for your device.
2. Install and Configure Bedrock Voice Chat server. Follow the guide at: https://github.com/Alaydriem/bedrock-voice-chat/wiki#2-run-the-bvc-server

> You must complete BOTH STEPS before you can install and configure the mod for Aternos.

3. Download and install the `no-net.mcaddon` package from Github Releases, specifically the `mods-` release: https://github.com/Alaydriem/bedrock-voice-chat/tags, or from Curseforge.

> You MUST download the `no-net.mcaddon` package.
> You MUST be using beta.13 or higher for Bedrock Voice Chat to run.

4. Double click the `no-net.mcaddon` package, and install it to your local Minecraft Bedrock client.
5. Create a new world, click on `Behavior Packs`, and install the Bedrock Voice Chat Realms + No-Net addon you created earlier.

<img alt="Enable the 'Realms + No-Net' package" src="https://github.com/user-attachments/assets/34b0b333-520e-4b41-9470-f542780075ca" />

6. Under experiments, enable Beta APIs
<img alt="Enable Beta APIs" src="https://github.com/user-attachments/assets/f8489b65-43d8-4e0b-a256-bed8b39463d5" />

7. Create your world, then immediate exit your world.
8. Head to your new worlds settings, and export the world.

<img alt="Export World is at the bottom" src="https://github.com/user-attachments/assets/9cf88647-ef81-4228-893c-deb21df675ed" />
<img alt="Export world confirmation page" src="https://github.com/user-attachments/assets/7588215f-fbac-461d-b3f2-8a1088dfafc1" />

Then save the world to a directory of your choosing

9. Find the `.mcworld` you _just_ exported, and change the file extension from `.mcaddon` to `.zip`
10. Login to Aternos, and upload the .zip file you just renamed.

<img alt="Upload World to Aternos" src="https://github.com/user-attachments/assets/134b3630-27db-474a-9d5a-80c080a93357" />

11. Ensure Aternos' version matches the behavior pack version, and Minecraft version that it supports. Bedrock Voice Chat's addons _are not_ backwards compatible, so you _must_ have an appropriate version of the server installed and running.

<img alt="Select the correct server version" src="https://github.com/user-attachments/assets/d8c1be05-5532-46f7-8068-5f7f986e284a" />

12. Login to the Bedrock Voice Chat client to the server you created in step #2, click on the settings cog at the bottom left, then click on `Proxy Connect` in the left sidebar. If this is your _first time_ visiting this page, you will need to sign-in again.

13. Add a new server using the button at the top. Add your Aternos Server domain name + port

<img alt="Add your aternos server details" src="https://github.com/user-attachments/assets/f5215cfd-9a49-4e73-bf92-cd1c218f8647" />

14. Connect to your server. You will be presented with connection information.

<img alt="Connect to your Aternos Server" src="https://github.com/user-attachments/assets/1f249009-e74f-4f4f-9950-499d09a472a9" />

15. Open Minecraft
* a) If you are on mobile or desktop where you can enter your custom server address + port EITHER
  * i) Enter the hostname of your BVC server and leave the port at 19132
  * i)) OR enter the IP listed under the `From another device on your LAN (phone, tablet)` section as your server address

b) If you are on console, first make sure your DNS server in your console is set to the IP address of your Bedrock Voice Chat server for BOTH the primary and secondary IP address. The click on "Hive" under featured servers. You will be seamlessly redirected to your Aternos Server.

> **Console requires the DNS responder, which is off by default.** Consoles cannot enter a custom server address, so they reach BVC by pointing DNS at your server. That responder is **disabled** unless the operator enables it:
>
> ```hcl
> server {
>     bedrock {
>         dns {
>             enabled = true
>         }
>     }
> }
> ```
>
> Port 53 must also be reachable from the console's network, and binding it needs elevated privileges (or `CAP_NET_BIND_SERVICE` on Linux). See [BVC Server Installation](https://github.com/Alaydriem/bedrock-voice-chat/wiki/BVC-Server-Installation#console-support-requires-the-dns-responder).

> DO NOT ENTER YOUR ATERNOS SERVER ADDRESS. BEDROCK VOICE CHAT WILL NOT WORK IF YOU CONNECT DIRECTLY AND DO NOT USE THE PROXY CONNECT FEATURE

16. Whitelist your players 

BVC is deny-by-default. Aternos must explicitly whitelist your players

```bash
bedrock-voice-chat-server user add --player <gamertag> --game minecraft
```

See the [Command Line Interface](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Command-Line-Interface) page for the full CLI reference (login codes, permission management, bootstrapping the first admin).

16. Enjoy Minecraft with Bedrock Voice Chat on Aternos.

<!-- metadata
title: "Does Bedrock Voice Chat Work with Aternos?"
topic: aternos
tags: rag
see_also:
  - label: "FAQ Discussion"
    url: "https://discord.com/channels/1158951318166183936/1466981979718418684"
-->
