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
