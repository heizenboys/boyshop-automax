# Boyshop Automax MVP

Mobile-first PWA starter for iPhone Safari.

## Current MVP features
- Product inventory with wheel photos and specs (size, width, PCD, ET, price, quantity, condition/status)
- Photo capture/upload from phone
- Caption template generator
- Experimental posting queue scheduler (Thailand local-market time windows)
- Manual posting assistant that copies caption and opens Facebook
- Dashboard and JSON backup/restore
- Local IndexedDB storage for products; localStorage for queue/settings

## Important limitations
- This is a local prototype, not a hosted production app.
- Data stays in the browser/device. Do not clear Safari website data before exporting a backup.
- No Facebook credentials are collected.
- Facebook Page publishing requires a Meta app, Page permissions/tokens, and backend token storage.
- Personal profile, groups, and Marketplace are not included in the supported automatic publishing path. The MVP uses a user-confirmed handoff for those destinations.
- The scheduler uses initial test time windows, not proven best-time analytics or live AI optimization.
- Caption generation is template-based in this MVP; connect an AI API through a secure backend in a later phase.

## Run locally
Serve this folder over HTTPS (or localhost) and open `index.html`. For iPhone installation, deploy to an HTTPS host, open in Safari, tap Share > Add to Home Screen.

## Suggested production architecture
PWA frontend -> authenticated backend -> PostgreSQL/Supabase + object storage -> scheduled worker -> Meta Graph API (Facebook Pages only) -> analytics ingestion.
Never put Meta access tokens or OpenAI API keys in browser JavaScript.
