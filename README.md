# StreamFlix V3 — YouTube-hosted creator edition

Phone-friendly static frontend for GitHub Pages, Supabase Auth/database/Edge Functions, and YouTube for video hosting and playback. No Cloudflare Stream account or card is required for this version.

## What works in this version

- Email/password account creation and sign-in through Supabase.
- Every new account receives the `viewer` role from the database trigger.
- Viewers can request creator access.
- Only an owner/admin can approve creator applications.
- Only approved creators/admins can submit YouTube video links.
- Video submissions are inserted as `pending` by a server-side Edge Function.
- Only an owner/admin can approve or reject pending videos.
- Public catalogue displays only approved videos.
- Creator's own submissions remain visible to that creator with their moderation status.
- The public homepage has no Admin button. The owner console is a separate unlisted URL.

## Important YouTube limitations

StreamFlix does not upload video bytes to YouTube. Creators first upload through YouTube (for example, the YouTube Android app), then submit the video URL in StreamFlix. A YouTube unlisted video is not truly private: anyone with its link may watch or share it before StreamFlix approval. Use YouTube's own visibility and copyright rules. Some videos may not allow embedding or may be unavailable in certain regions.

## 1. Supabase database

You already created the project and ran the initial SQL and YouTube ID migration. Now run `supabase/youtube-security-hardening.sql` in Supabase → SQL Editor → New query. This is important because it removes older browser-side profile/video write policies and leaves privileged changes to Edge Functions.

## 2. Supabase Edge Functions

This project deploys four functions:

- `request-creator`: authenticated user requests creator access.
- `review-creator`: admin approves/rejects creator requests and assigns the role server-side.
- `submit-video`: approved creator submits a validated YouTube URL as pending.
- `review-video`: admin approves/rejects pending videos.

Supabase's deployed runtime provides `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`. Do not put the service-role key in the website or GitHub repository.

## 3. GitHub Actions secrets

In the GitHub repository open Settings → Secrets and variables → Actions → New repository secret. Add:

- `SUPABASE_ACCESS_TOKEN`: Supabase personal access token.
- `SUPABASE_PROJECT_REF`: project reference from Supabase Project Settings → General.

The workflow deploys the four functions when the `supabase/` folder or workflow changes are pushed to `main`.

## 4. Supabase Edge Function secret

In Supabase → Edge Functions → Secrets add:

- `APP_ORIGIN`: exact GitHub Pages origin, for example `https://YOUR-USERNAME.github.io`.

For a GitHub Pages project site, the origin does not include `/YOUR-REPOSITORY`. This setting is used for CORS. Do not add Cloudflare secrets; this version does not use Cloudflare.

## 5. Configure and publish the website

1. Upload the contents of this project to the root of your existing GitHub repository. Keep `.github/` and `supabase/` folders intact.
2. Commit to the `main` branch.
3. In GitHub → Settings → Pages choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. Open the GitHub Pages website and enter your Supabase Project URL and publishable key (or legacy anon key) in the Connect panel.
5. Create your own account and sign in.

The Project URL and publishable/anon key are browser credentials. Never use a Supabase secret key or service-role key in the website.

## 6. Make your account the first administrator

After creating your own account, open Supabase → Authentication → Users and copy your user's UUID. In SQL Editor run this statement with your own UUID:

```sql
update public.profiles
set role = 'admin'
where id = 'YOUR-USER-UUID';
```

Do this only for your own account. There is no public admin registration. The profile role is read-only from the browser after the hardening migration.

## 7. Private owner console

Open this unlisted page after deployment:

`https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/sf-owner-console-9f2c7.html`

It redirects to the admin view. You must sign in with the account whose database role is `admin`. The unusual URL and `robots.txt` are not security boundaries; the server-side role checks in the Edge Functions are the protection. Anyone who learns the URL can reach the sign-in page, but non-admin accounts cannot use the owner actions.

## 8. Creator workflow

1. User registers and signs in.
2. User requests creator access.
3. Owner opens the private console and approves the request.
4. Approved creator uploads a video to YouTube using their own YouTube account.
5. Creator submits the YouTube URL, title, description and category in StreamFlix Creator Studio.
6. The submission is saved as pending.
7. Owner previews it on YouTube and approves/rejects it in the private console.
8. Approved videos appear in the public catalogue.

## Production cautions

This is a starter implementation, not a security audit. Add abuse reporting, moderation/audit logs, rate limits, creator upload quotas, privacy policy, terms, copyright/takedown handling and account recovery before opening widely. Do not sell subscriptions or label content as access-controlled premium: YouTube links and embeds do not provide StreamFlix-controlled premium playback. Use only content creators own or are licensed to distribute.
