# LiveCue

LiveCue is a free, browser-based live sound cue player for theater, events, dance recitals, church services, and any live performance.

It lets you build shows with sequential **Cues** (triggered by the big GO button) and ad-lib **Hits** (colored buttons for sound effects), with multiple sounds playing at the same time.

## Features

- Multiple simultaneous audio playback
- Sequential cue playback with a big **GO** button
- Hits grid for ad-lib sound effects
- Per-cue settings: volume, pan, fade in/out, loop, stop others
- Master volume, pause, and stop all
- Shows saved locally in the browser (IndexedDB)
- Completely offline-capable after loading

## Run locally

Just open `index.html` in any modern browser.

## Deploy to Vercel

1. Push this repository to GitHub
2. Import the repo in [Vercel](https://vercel.com)
3. Deploy (no build step needed — it's a static site)

Or use the Vercel CLI:

```bash
npm i -g vercel
vercel
```

## License

MIT
