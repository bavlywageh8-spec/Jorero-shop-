# JORERO — Wear Your Mood

Luxury-minimal fashion storefront starter with EGP pricing, five-click hidden admin entry, admin dashboard preview, and a support-chat interface.

## Run locally
Open `index.html` in a browser, or serve this folder with a local static server. The storefront sample catalogue and chat demo use browser localStorage. This is a front-end preview, not a production e-commerce backend.

## Hidden admin entry
Click the JORERO wordmark five times quickly (within about 1.8 seconds) to open `admin.html`.

## Secure admin authentication (required before launch)
1. Create a Supabase project.
2. Enable Email/Password authentication.
3. Create the administrator account using `jorero1@gmail.com` and a NEW strong password. Do not reuse a password shared in chat.
4. Run `database/schema.sql` in Supabase SQL Editor.
5. Create a `profiles` row for the admin user if your signup flow does not create one, then set its `role` to `admin` using the SQL comment at the end of the schema.
6. Add the Supabase JS v2 client and configure `window.JORERO_CONFIG = { url: 'YOUR_SUPABASE_URL', anonKey: 'YOUR_SUPABASE_ANON_KEY' }` before `assets/js/admin.js` in `admin.html`. The anon key is intended for browser use with correctly configured RLS. NEVER use the service_role key in the browser.
7. Implement server-side/Edge Function flows for anonymous visitor chat, order placement, and any privileged actions before public launch. Review and test all RLS policies.

## Current demo limitations
- Sample products and chat messages are stored in localStorage and are only visible in the same browser.
- The admin login intentionally does not accept hardcoded credentials. It requires Supabase Auth plus an admin role.
- Product detail, checkout, customer account, order tracking, payment, and cross-device real-time support chat still require backend implementation.
- Replace demo image URLs with licensed brand photography and upload product images to Supabase Storage.

## Files
- `index.html`: storefront homepage and chat widget
- `admin.html`: hidden admin login and dashboard shell
- `assets/css/style.css`: responsive visual system
- `assets/js/app.js`: demo catalogue, cart count, logo gesture, chat UI, language toggle
- `assets/js/admin.js`: Supabase-auth-ready admin shell and local demo management
- `database/schema.sql`: initial Supabase schema and RLS policies
