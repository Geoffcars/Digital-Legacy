LegacyLock — Vercel-ready (Serverless)
======================================

What’s included:
- public/: static site files (index.html, donate.html, contact.html, vault.html, login.html, executors.html, logo.svg, style.css, optional hero.jpg)
- api/mpesa-stk.js: Vercel serverless function to perform M-Pesa STK Push (Daraja sandbox)
- api/send-email.js: Vercel serverless function to send emails via SMTP (Nodemailer)
- package.json: includes dependencies (node-fetch, nodemailer)

Environment variables to set in Vercel (Project Settings → Environment Variables):
- MPESA_CONSUMER_KEY
- MPESA_CONSUMER_SECRET
- MPESA_SHORTCODE (sandbox: 174379)
- MPESA_PASSKEY
- MPESA_CALLBACK_URL (public callback URL for Daraja to POST results; can be a Vercel endpoint)
- EMAIL_HOST (SMTP host, e.g., smtp.gmail.com)
- EMAIL_PORT (465 or 587)
- EMAIL_USER (SMTP username/email)
- EMAIL_PASS (SMTP password or app password)

How to deploy:
1. Install Vercel CLI (optional): `npm i -g vercel`
2. From the project root (where package.json lives), run `vercel` and follow the prompts.
3. Set the environment variables in the Vercel dashboard (or via `vercel env add`).
4. Test the site: the frontend is hosted under your Vercel domain. The endpoints are:
   - POST /api/mpesa-stk  -> body: { amount, phone }
   - POST /api/send-email -> body: { name, phone, email, message }

M-Pesa Sandbox notes:
- Register at https://developer.safaricom.co.ke/ and create an app to obtain Consumer Key and Consumer Secret for the sandbox.
- Use shortcode 174379 and the sandbox passkey for initial testing.
- The callback URL must be publicly reachable. For development use, you can use a public tunnel (ngrok) or configure a Vercel endpoint to receive callbacks.

PayPal:
- Donate button posts to PayPal with business email: geofcars@gmail.com

PNG logo created: Yes (public/logo.png)

If you want, next I can:
- Deploy this to a Vercel project for you (you'll need to connect your Vercel account or run the CLI locally).
- Add server-side validation and reCAPTCHA to the send-email endpoint to reduce spam.
- Create a production-ready auth flow (Auth0 / Firebase) integrated with the vault pages.