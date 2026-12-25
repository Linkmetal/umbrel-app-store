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
- It uses the `small-int8` model on the CPU. To change it, edit `command` in `linkmetal-whisper/docker-compose.yml`.
