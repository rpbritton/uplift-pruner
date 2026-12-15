<img src="static/icon.svg" alt="Uplift Pruner Logo" width="160">

# Uplift Pruner

A tool to remove chairlift and shuttle segments from mountain bike activities to show accurate riding stats.

**Website**: https://uplift-pruner.rbritton.dev

![Editor Screenshot](static/editor-screenshot.png)

## How It Works

1. Connect your Strava account
2. Select an activity
3. Choose which uplift segments to remove
4. Upload the cleaned activity back to Strava

## Development

```bash
mise install
mise exec -- npm ci
mise exec -- npm run dev
```

## Environment Variables

- `PUBLIC_STRAVA_CLIENT_ID`
- `STRAVA_CLIENT_SECRET`
- `PUBLIC_CARTO_API_KEY`
- `SESSION_SECRET`

## Deployment

Deploy to Cloudflare Pages:

- Build command: `mise exec -- npm run build`
- Output directory: `.svelte-kit/cloudflare`

## Tech Stack

SvelteKit, Cloudflare Pages, @garmin/fitsdk, Leaflet

## License

MIT
