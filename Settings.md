Bedrock Voice Chat provides several customizable settings to enhance your experience. To access the settings, use the gear icon in the bottom left of the BVC menu to access them.

## Audio Settings
The Audio settings page allows you to modify your individual audio settings, including your input and output device, and any audio modifications

<img alt="Screenshot 2025-10-21 203054" src="https://github.com/user-attachments/assets/57d49ffb-5411-4a6d-a834-89eb14122a47" />

### Audio Input and Output Device

By default, BVC will use your platform's default communication device and speaker, however using the provided dropdowns BVC can be configured to capture any specific microphone and output to any dedicated audio device.

#### Windows
On Windows, both the default Windows audio drivers and ASIO drivers are supported.

> All input audio is mixed to mono, regardless of the origin device

### Noise Suppression

#### Built-in Noise Gate

If you are not using a VST chain or any system noise filtering, BVC provides a built-in noise-gate that functions identically to OBS' noise-gate filter in audio settings. The defaults values provide a "good enough for most" set of settings to eliminate any background noise and hum from you ambient environment, such as fans, mouse clicks, and keyboard clicking. The adjustment dials can be used to fine tune the noise gate

## Keybinds

The Keybinds page lets you bind global shortcuts, which work while Minecraft has focus:

| Action | Description |
|---|---|
| Toggle Mute | Stop and resume transmitting your microphone. |
| Toggle Deafen | Mute and unmute all incoming audio. |
| Toggle Recording | Start and stop a recording session. |
| Push to Talk | Transmit only while the bound key is held. |

## Recording Settings

Audio recordings let you review past sessions and export individual players to separate audio files — either BWAV (`.wav`) or MP4 with Opus audio. See [Recording](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Recording) for the full workflow.

<img alt="Screenshot 2025-10-21 203102" src="https://github.com/user-attachments/assets/a932edf7-38de-4559-9991-7b580ef1eaaa" />

## Other Settings Pages

| Page | What it does |
|---|---|
| Account | Your signed-in identity and connected servers. |
| Audio Library | Upload and manage audio clips. Requires the `audio_upload` permission. |
| Proxy Connect | Connect to Aternos and other no-net hosts. See [Aternos Support](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Aternos-Support). |
| Realms Connect | Connect to a Realm. See [Bedrock Realms Support](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Bedrock-Realms-Support). |
| WebSocket | Local control API, used by the [Stream Deck app](https://github.com/Alaydriem/bedrock-voice-chat/wiki/Stream-Deck-App). |
| About | Version and build information. |

<!-- metadata
title: "BVC Client Settings"
topic: settings
tags: rag
-->
