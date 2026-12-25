# Linkmetal Umbrel App Store

A community app store for [umbrelOS](https://umbrel.com).

## Install

In umbrelOS, open **App Store → ⋯ → Community App Stores** and add:

```
https://github.com/Linkmetal/umbrel-app-store
```

## Apps

### Whisper

Local speech-to-text for Home Assistant, using [wyoming-faster-whisper](https://github.com/rhasspy/wyoming-faster-whisper).

1. Install **Whisper**. The first start takes a few minutes while the model downloads.
2. In Home Assistant, add the **Wyoming Protocol** integration with host `127.0.0.1` and port `10300`.
3. Choose it as the speech-to-text engine under **Settings → Voice assistants**.

- There is no web interface, so opening the app from the dashboard shows nothing.
- Wyoming has no authentication, so the port is only reachable from the Umbrel itself. This works with the Home Assistant app from the official store on the same Umbrel.
- The speech model is [chosen automatically](https://github.com/rhasspy/wyoming-faster-whisper#which-backend-auto-picks) for the language of each request. It downloads on the first command in that language, so that one may fail or be slow.

### Magnitude

Run open AI models on your own hardware with [Magnitude](https://github.com/magnitudedev/magnitude).

1. Install **Magnitude** and open it. Sign in with the password umbrelOS shows for the app.
2. Download a model from the app. Models are large, so check your free disk space first.
3. Connect other apps with the same password as the API key:
   - OpenAI-compatible: `http://umbrel.local:10100/inference/v1`
   - Anthropic-compatible: `http://umbrel.local:10100/inference/anthropic`

- umbrelOS passes a supported GPU to the app automatically. Without one, it runs on the CPU.
- Downloaded models are not included in umbrelOS backups.

### Transmission VPN

[Transmission](https://transmissionbt.com) with all its traffic sent through Proton VPN, using [Gluetun](https://github.com/qdm12/gluetun). If the VPN disconnects, downloads stop. You need a paid Proton VPN plan.

1. In your [Proton account](https://account.proton.me/u/0/vpn/WireGuard), turn on **NAT-PMP (Port Forwarding)** and create a WireGuard configuration. Copy only the `PrivateKey` value.
2. Install **Transmission VPN**. In its settings, paste the key in `WIREGUARD_PRIVATE_KEY` and save. Until then, all traffic is blocked.
3. If you use Radarr or Sonarr, select **Transmission VPN** in their settings in place of Transmission.
4. Uninstall the official Transmission app. Do not keep both: they answer to the same name, so downloads could go to the one without the VPN.

To check which IP address Transmission uses, run this on your Umbrel. It must not be your home IP address:

```sh
sudo docker exec linkmetal-transmission_server_1 curl -s https://ipinfo.io/ip
```

- Finished downloads go to the same **Downloads** folder as the official app.
- To use another country, change `SERVER_COUNTRIES` in the app's settings.
- If Transmission stays offline after the VPN restarts, restart the app.

### Kokoro Bridge

Makes the official Kokoro app usable from Home Assistant, which runs on the host network and cannot reach it otherwise.

1. Install **Kokoro** from the official store, then **Kokoro Bridge**.
2. In a text-to-speech integration that supports OpenAI-compatible servers, such as [OpenAI TTS](https://github.com/sfortis/openai_tts), use the endpoint `http://127.0.0.1:8880/v1/audio/speech` with no API key.

- There is no web interface, and the port is only reachable from the Umbrel itself.
