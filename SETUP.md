# JARVIS STORE — GitHub-ready starter

A responsive bilingual (English / Urdu) static website with a private Supabase-backed admin area for uploading Jarvis apps, AI models and tools.

## Included
- Hybrid dark futuristic storefront, responsive on mobile and desktop
- English / Urdu language toggle
- Store category filters
- Supabase email/password admin sign-in
- Admin upload form for ZIP, APK, model and tool files
- Store item publishing, listing and deletion
- GitHub Actions deployment to GitHub Pages
- Supabase database and Storage security policy starter

## Important before going live
This ZIP is a GitHub-ready website starter, not a fully configured hosted service. You must create a Supabase project and connect it. No Supabase account, project, admin user, payment account or domain is created by this ZIP.

## 1. Create a GitHub repository
1. Sign in to GitHub and create a new **Public** repository named `jarvis-store` (GitHub Pages on a private repo may require a paid plan).
2. Upload the contents of this ZIP to the repository root. Do not upload the ZIP as one nested file.
3. Ensure the workflow file is at `.github/workflows/deploy.yml`.
4. In repository Settings → Pages → Build and deployment, choose **GitHub Actions**.
5. Push/commit to the `main` branch. Open Actions and wait for the Pages deployment to finish.

## 2. Create Supabase backend
1. Create a project at https://supabase.com/.
2. In Project Settings → API, copy the Project URL and the publishable/anon key.
3. Edit `config.js` and paste those two values into `supabaseUrl` and `supabaseAnonKey`. The browser anon key is public by design; never paste a `service_role` or secret key.
4. In Supabase → SQL Editor, run `supabase/schema.sql`.
5. In Supabase → Storage, create a **private** bucket named `store-files`. Set a suitable file-size limit and allowed MIME types for your releases.
6. In Authentication → Users, create your own admin user with email/password.
7. In SQL Editor, run this statement, replacing the UUID with your own Auth user ID (find it in Authentication → Users):
   `insert into public.admin_users (user_id) values ('YOUR-AUTH-USER-UUID');`
8. Commit the updated `config.js` to GitHub and wait for deployment.

## 3. Admin use
1. Open your deployed site and press **Admin**.
2. Sign in with the Supabase admin email/password.
3. Upload an item, choose App / AI Model / Tool, add description and version, select a file, and choose whether to publish immediately.
4. Published items appear in the public store. Downloads use short-lived signed URLs.

## Security notes
- Only user IDs explicitly listed in `public.admin_users` can manage items and storage.
- Do not expose a Supabase service-role key in browser files or GitHub.
- This starter limits uploads to 500 MB in the browser code. Supabase project/bucket limits may be lower.
- The SQL policies make the bucket private. Public visitors should not be able to list or directly read storage objects.
- Before public commercial launch, add server-side download counting, rate limits, malware scanning, file type validation, audit logs, backups and a dedicated Edge Function for public signed downloads. The current UI does not yet implement payments, referrals, app device activation or download analytics.
- GitHub Pages hosts the static frontend only. Supabase provides authentication, database and file storage.

## Local preview
You can open `index.html` directly for the static design preview. Supabase features require `config.js` and a deployed HTTPS origin.

## Project structure
```text
jarvis-store/
├── .github/workflows/deploy.yml
├── assets/
├── supabase/schema.sql
├── app.js
├── config.js
├── index.html
├── styles.css
└── SETUP.md
```
