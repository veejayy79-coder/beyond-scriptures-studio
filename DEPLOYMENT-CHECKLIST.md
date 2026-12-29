# Phone-only deployment checklist

- [ ] Create GitHub account/repository.
- [ ] Upload this folder's contents.
- [ ] Deploy `public/` with Cloudflare Pages (no build command; output directory `public`).
- [ ] Create Supabase project.
- [ ] Run `supabase/schema.sql` in SQL Editor.
- [ ] Connect dashboard with Project URL + public anon/publishable key.
- [ ] Add a test topic and confirm it remains after reloading.
- [ ] Keep private keys out of the browser and repository.

**Important:** Completion of this checklist deploys the dashboard and cloud topic queue only. AI production and YouTube publishing are a separate backend stage and cannot honestly be described as active until tested with the necessary credentials and compute.
