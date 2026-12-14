# Md Hridoy — Portfolio Website + Separate Admin Panel

এটি একটি static public portfolio website এবং আলাদা `/admin/` dashboard। Website-এর কনটেন্ট, ছবি, services, metrics, case studies, process, tools, testimonials, packages, FAQ, contact links, theme colours, fonts এবং section visibility Admin Panel থেকে পরিবর্তন করা যায়। Content ও image Netlify Blobs-এ সংরক্ষিত হয়। Admin password server-side salted scrypt hash হিসেবে সংরক্ষিত হয়; plain-text password website file-এ রাখা হয় না।

## Project structure

- `index.html` — Public website
- `styles.css`, `site.js` — Public website design and rendering
- `admin/index.html` — Separate admin login/dashboard
- `admin/admin.css`, `admin/admin.js` — Admin UI
- `assets/default-content.json` — Initial demo content
- `netlify/functions/api.mjs` — Secure API, login, password setup, content storage and image upload
- `netlify.toml` — Netlify publishing, function routing and security headers

## Important demo-content warning

Default case studies are labelled **DEMO SCENARIO — NOT A CLIENT RESULT**. Testimonials and performance values are placeholders. They are not real client claims. Replace them with verifiable evidence before presenting the portfolio to buyers. Never publish invented ROAS, revenue, client names or testimonials.

## Deploy free using GitHub + Netlify

This project uses Netlify Functions and Netlify Blobs. Do not use a plain static host that cannot run serverless functions and persistent storage. Netlify currently lists a Free plan with 300 credits per month, hard monthly limits, Functions and Blob storage; when the free limit is reached, the project may pause until the next billing cycle. Check current plan details before launch: https://www.netlify.com/pricing/ and https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/credit-based-pricing-plans/.

### Step 1 — Create a GitHub repository

1. Create or sign in to https://github.com/.
2. Click **New repository**.
3. Name it `md-hridoy-portfolio`.
4. For easiest setup, choose **Public**. Do not upload passwords, tokens or private client data into GitHub.
5. Extract this project ZIP on your computer.
6. Open the repository and choose **Add file → Upload files**.
7. Upload all files and folders from inside the `hridoy-portfolio` folder (not the ZIP itself).
8. Commit the files.

### Step 2 — Import the repository into Netlify

1. Create/sign in at https://app.netlify.com/.
2. Choose **Add new project → Import an existing project**.
3. Select GitHub and authorize Netlify.
4. Select `md-hridoy-portfolio`.
5. Publish directory: `.` (the `netlify.toml` already defines it).
6. Build command: leave blank.
7. Click **Deploy**.
8. Wait for the first deployment to finish. Netlify will provide a temporary `*.netlify.app` address.

Official instructions: https://docs.netlify.com/start/quickstarts/deploy-from-repository/.

### Step 3 — Add two server environment variables BEFORE first admin setup

In Netlify:

1. Open your site.
2. Go to **Site configuration / Project configuration → Environment variables** (the exact menu wording can change).
3. Add these variables for the Production deploy context:

`ADMIN_SETUP_KEY`

- Make a long random one-time setup key (at least 32 random characters).
- This is NOT your admin password. It is only used once to initialize the admin account.

`SESSION_SECRET`

- Generate a separate long random secret (at least 48 random characters).
- Keep it private. Never paste it into the website, GitHub, or a public chat.

4. Save the variables.
5. Trigger a new production deploy so the Function receives the variables.

### Step 4 — Create your own admin password

1. Open `https://YOUR-SITE.netlify.app/admin/`.
2. The first-time setup screen will appear.
3. Enter the `ADMIN_SETUP_KEY` you created in Netlify.
4. Create your own strong admin password (minimum 12 characters; use a unique password).
5. Confirm it and create the account.
6. After successful setup, the password is stored as a salted hash in Netlify Blobs. The one-time setup route refuses further setup after the admin account exists.
7. You can optionally remove `ADMIN_SETUP_KEY` from Netlify environment variables after successful setup. Keep `SESSION_SECRET`; it is needed for login sessions. If you remove the setup key, no one can re-run first-time setup unless you deliberately add a new key and reset the stored admin account through a controlled server-side process.

### Step 5 — Edit the website

1. Open `/admin/` and sign in with your admin password.
2. **Content editor**: edit all text and settings in the visual editor. Expand **Advanced: edit the complete JSON file** only if you are comfortable with JSON.
3. **Image manager**: upload a JPG, PNG, WEBP or GIF up to 4 MB; choose the destination field; click **Use this image**.
4. Click **Save changes**. The public site reads the saved content from Netlify Blobs.
5. Click **Preview website** to check the result.
6. Download a JSON backup periodically.

### Step 6 — Add your real contact information and proof

Update these fields in Admin Panel:

- Site: name, role, email, WhatsApp URL, LinkedIn URL and booking link.
- Hero: headline, subheadline, button labels, profile image and availability.
- About: introduction and photo.
- Services: your current offers and benefit statements.
- Metrics: only real, attributable CTR, CPC, CPA, ROAS or conversion rate data.
- Case studies: problem, action, verified outcome and a genuine screenshot.
- Testimonials: genuine client feedback and permission to publish it.
- Packages: actual scope and pricing, or replace prices with a consultation offer.
- Theme: background/card/text/accent colours and Google Font family names.
- Display: show or hide individual website sections.

### Step 7 — Optional custom domain

You can use the free `*.netlify.app` subdomain. A custom domain name usually costs money to register. If you already own a domain, add it in Netlify **Domain management → Add a domain**, then follow the DNS instructions from Netlify and your domain registrar. Netlify provides HTTPS/SSL for supported custom domains.

## Admin Panel security notes

- Admin login uses an HttpOnly, Secure, SameSite=Strict session cookie.
- Password is stored as a salted scrypt hash, not as readable text.
- Image uploads require an authenticated session and are limited to 4 MB and image MIME types PNG/JPEG/WEBP/GIF.
- The admin route includes `noindex,nofollow`, but that does not replace authentication. Authentication is enforced by the server API.
- Use a unique password and keep `SESSION_SECRET` private.
- Do not share admin credentials or upload confidential customer information.
- Use HTTPS (Netlify provides it on the deployed site).
- The Free plan has usage limits. Monitor Netlify usage and avoid unexpectedly large traffic or very frequent image uploads.

## Change admin password

Admin Panel → **Account & settings** → enter current password and a new password of at least 12 characters. You will be signed out and must log in again.

## Local development (optional)

Install Node.js 20 or newer. In this folder run:

```bash
npm install
npx netlify dev
```

For local login/setup, create a local `.env` file with `ADMIN_SETUP_KEY` and `SESSION_SECRET`. Do not commit `.env`. Local Netlify Blobs use a local development store and are separate from production data.

## Known limitations / future improvements

- This is a single-admin starter, not a multi-user CMS.
- It does not yet include drag-and-drop page building, blog publishing, contact-form inbox, analytics integration or multi-language editing.
- The visual editor exposes the complete content structure; the advanced JSON editor is available for fields that need more flexibility.
- Netlify Blobs is key-value storage, suitable for this small portfolio CMS. For a large multi-editor content platform, use a dedicated database/CMS.
