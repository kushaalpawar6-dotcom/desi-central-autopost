# AI Reels Maker

A separate app inside the Desi Central AutoPost repository.

## Open the app
Once GitHub Pages is enabled for this repository, open:
https://kushaalpawar6-dotcom.github.io/desi-central-autopost/ai-reels-maker/

## Current build
- Supabase email magic-link authentication
- Private per-user Reel projects, scenes and asset records
- Authenticated Supabase Edge Function: generate-reel-plan
- AI script, hook, caption, hashtags and scene prompts (requires an OpenAI API key secret)

## Required setup
1. In Supabase project `ehbzudolonjrgwtxsrxg`, add the Edge Function secret `OPENAI_API_KEY`.
2. Configure Supabase Auth email sign-in and the site's redirect URL.
3. For rendered MP4s, connect a video generation provider (e.g. Runway or fal) and a rendering worker (FFmpeg).
4. Add a licensed stock footage provider and an approved music source.
5. Configure Meta Instagram Graph API publishing only for eligible professional accounts and approved permissions.

Never put provider secret keys in this public frontend repository. Store them as Supabase Edge Function secrets.
