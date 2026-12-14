# StudioShelf

A public design gallery where visitors can browse designs, like them, rate them, and leave reviews.

## Files

- `index.html` — the website.
- `setup.sql` — creates the Supabase database tables, storage bucket, and starter access policies.

## Before publishing

1. Create a project at [Supabase](https://supabase.com/).
2. Open **SQL Editor**, paste the contents of `setup.sql`, and run it.
3. In Supabase, open **Project Settings → API** and copy the **Project URL** and **anon/public key**.
4. Edit `index.html`. Replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_ANON_KEY` with those values.
   - Use only the anon/public key in this browser website.
   - Never put the `service_role` key in `index.html`.
5. Upload `index.html` and `setup.sql` to the root of your GitHub repository.
6. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select your main branch and `/ (root)`, then save.
7. Wait for GitHub Pages to publish, then open the Pages URL.

## Upload limits

The starter website accepts either 1–15 images or one PDF per design. Each file can be up to 25 MB. A PDF and images cannot be mixed in the same design upload.

## Important

This is a starter/demo with public posting enabled. It does not include account sign-in or strong spam protection. Add authentication, moderation, CAPTCHA/rate limiting, and stricter database policies before a large public launch. The website needs the Supabase setup; GitHub Pages alone cannot store shared uploads or reviews.
