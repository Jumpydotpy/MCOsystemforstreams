# Minecraft Overlay Builder v.1 — Electron App

TikTok livestream overlay that tracks Minecraft deaths via log watching.

## To run in development

```
npm install
npm start
```

## To build the .exe installer

```
npm install
npm run build
```
The installer will be in the `dist/` folder.

## How to use

1. Launch the app — the Setup window opens
2. Paste your Minecraft `latest.log` path
3. Enter your Minecraft username
4. Set starting lives
5. Pick the TikTok gift viewers send to save you
6. Hit **START STREAM**
7. The Overlay window opens — add it as a **Window Capture** source in OBS or TikTok Live Studio

## Webhook URLs (for TikFinity)

Once stream starts, URLs appear in the setup window:

- `POST http://localhost:8833/death?amount=1` — remove lives
- `POST http://localhost:8833/gift?amount=1`  — add lives (change amount)
- `POST http://localhost:8833/reset`          — reset overlay
