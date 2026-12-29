# Beyond the Scriptures — Cloud Studio starter

This is **deployment stage 1**, a mobile-first static dashboard with an optional Supabase-backed topic queue. It is designed to be opened from an Android phone in a browser and hosted on a free static-site tier.

## What works in this stage
- Mobile-responsive dashboard.
- Weekly target and publishing schedule display.
- Add and view topic ideas in demo mode.
- Connect to a Supabase project and persist topic ideas in its database.

## What is not implemented yet
This is not a complete AI video factory. It does not yet research topics, generate scripts/audio/video, run scheduled jobs, or upload to YouTube. Those functions require a backend worker and external AI/Google credentials. A free static host cannot render 8–12 minute videos by itself. Free compute tiers have limits and may sleep, restrict background jobs, or change their quotas.

## Deploy the dashboard from an Android phone
1. Create a GitHub account and a new repository named `beyond-scriptures-studio`.
2. Upload the contents of this folder, keeping `public/index.html` and `supabase/schema.sql` in their folders.
3. In Cloudflare Pages, choose **Create a project → Connect to Git** and select the repository.
4. Framework preset: **None**. Build command: leave blank. Build output directory: `public`.
5. Deploy. Open the generated `pages.dev` URL on your phone.

Alternative: use any static host that serves the contents of `public/` as the site root.

## Connect Supabase
1. Create a Supabase project on its free plan.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Project Settings → API, copy the Project URL and the publishable/anon key.
4. Open the deployed dashboard and paste those two values into **Connect cloud database**.
5. Enter your email and tap **Send sign-in link**. Open the magic link on the same device, then return to the dashboard. The topic table is restricted to the signed-in account.

Security note: the browser must only receive the public anon/publishable key. Never put a Supabase `service_role` key, Google client secret, refresh token, or other private credential into the HTML, GitHub repository, or chat. The included SQL uses `user_id` ownership and row-level security to restrict each signed-in user to their own topics.

## Next stage for actual automation
A secure backend needs:
- Supabase Auth and owner-scoped row-level security.
- A scheduled queue/worker for Monday, Wednesday and Friday at 17:00 Africa/Lagos.
- A script-generation provider (free tiers are rate-limited and not guaranteed).
- A TTS engine and FFmpeg rendering worker.
- Object storage for rendered MP4s and thumbnails.
- Google OAuth with YouTube Data API upload scope and refresh-token storage on the server only.
- Automated quality gates and failure alerts.

Do not claim unattended publishing until the worker is deployed, OAuth is connected, and an end-to-end test succeeds. Start with private or unlisted uploads before enabling public publishing.
