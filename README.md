# PointLearn — Point your camera and learn what you see

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Live app:** https://pointlearn.pollinations.app

Point your phone at anything — a rock, a plant, a building, a machine — and learn what you're looking at. Built for Pollinations quest [#20023](https://github.com/pollinations/pollinations/issues/20023).

## How it works

1. **Connect** your Pollinations account (one tap, free) — analysis bills to your own balance, about a tenth of a cent per photo.
2. **Point & shoot** with your camera (rear camera by default, flip to selfie), or upload a photo, or try a built-in sample.
3. **Pick a lens** — Auto, Nature, Rocks & geology, Art & buildings, Food, Machines & tech, or Explain like I'm 5 — and hit **Analyze**.
4. **Learn**: what you're looking at, key facts, a deeper explanation, and a fun fact. Ask follow-ups about the same photo, or listen to the explanation read aloud.

## Under the hood

- 100% static single-page app (`index.html`, no build step, no tracking, no data stored).
- Live camera via `getUserMedia`; photos are resized in the browser (max 640px JPEG) before being sent.
- Vision via Pollinations `gen.pollinations.ai/v1/chat/completions` with a vision model (default `z-ai/glm-5.3-flash`, switchable to `openai/gpt-5.4-nano` or `deepseek/deepseek-v4.1-flash`).
- Voice via Pollinations `/v1/audio/speech` (`microsoft/mai-voice-2.1-flash`).
- Sign-in via the `<polli-connect>` drop-in (Pollinations Pay / BYOP): the visitor's key is read from the element and sent only as an `Authorization: Bearer` header — never in a URL, never stored. No key is pasted anywhere.
- Publishable app key with earnings enabled, redirect URIs locked to the live app URL.

## Screenshots

![PointLearn screenshot](screenshot.png)
