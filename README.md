# GovGuide India (Next.js + Postgres)
## Run locally
1. `cp .env.example .env` and fill values (free DB: Neon or Supabase; Google OAuth client from console.cloud.google.com, redirect `http://localhost:3000/api/auth/callback/google`)
2. `npm i && npx prisma db push && npm run seed && npm run dev`
3. Admin: sign in at `/admin` with an email listed in ADMIN_EMAILS.
## Deploy (Vercel)
Push to GitHub, import in Vercel, add the .env values (use your live URL for NEXTAUTH_URL/SITE_URL), add the live Google redirect URI, deploy. Run `npx prisma db push` once against the production DATABASE_URL.
## Content upkeep
Update `lastVerified` on every edit; review pages older than 90 days; triage the Outdated-info reports on /admin; have a native speaker review Telugu/Hindi changes.
## Not yet built
Bookmark sync, i18n routing/language switcher, search UI, category filter, dark-mode toggle (see the standalone HTML demo for those UIs).
