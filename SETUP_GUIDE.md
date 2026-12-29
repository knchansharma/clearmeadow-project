# Beginner-Friendly Setup Guide (100% Free Tools)

This guide walks you through everything step by step—no prior deployment experience needed!

Everything below uses **free tiers**:
- **React + Vite** (free & open source)
- **Web3Forms** (free tier for email delivery — no backend needed)
- **Google Analytics 4** (free visitor tracking)
- **GitHub** (free code hosting)
- **Vercel** (free Hobby plan with automatic HTTPS + auto-deploy on every GitHub push)

---

## Step 1: Customize Your Clinic Details (Optional)

Right now the website uses fictional clinic details (**Clearmeadow Clinic**).  
Whenever you want to change the clinic name, address, phone number, timings, services, or doctor names, open just **one file**:

- `src/config/clinicConfig.js`

Also update the page title/description inside `index.html` if you rename the clinic.

---

## Step 2: Get Your Free Web3Forms Key (So Emails Reach You)

Web3Forms sends contact form submissions straight to your email inbox for free.

1. Visit **https://web3forms.com**
2. Enter the **email address** where you want to receive contact form messages.
3. Click **Create Access Key**.
4. Open your email inbox and copy the **Access Key** Web3Forms sends you.
5. Keep it handy—you will paste it into Vercel in Step 5 (never paste it directly into code or commit it to GitHub!).

> **Good to know:** You do **not** need a password or credit card. When a visitor submits your form, Web3Forms emails you their name, phone, email, chosen service, and message. Your repo stays clean because the key lives in an environment variable (`VITE_WEB3FORMS_ACCESS_KEY`).

---

## Step 3: Get Your Free Google Analytics 4 (GA4) Measurement ID

GA4 tracks how many visitors come to your site, where they come from, and which buttons they click (including **Book a Visit**, phone clicks, and contact form submissions!).

1. Visit **https://analytics.google.com** and sign in with a Google account.
2. Click **Start measuring** (or **Admin → Create → Property**).
3. Enter a property name (for example: `Clearmeadow Clinic Website`) and choose your timezone & currency.
4. When asked to set up a **Data Stream**, choose **Web**.
5. Enter your website URL (you can update it after Vercel gives you a `.vercel.app` link) and stream name.
6. Copy your **Measurement ID** — it starts with **`G-`** (for example: `G-AB12CD34EF`).
7. Keep it handy for Step 5!

---

## Step 4: Put Your Project on GitHub

GitHub stores your code safely online and connects to Vercel for automatic deployments.

1. Create a free account at **https://github.com** (if you don't already have one).
2. Click the **`+`** icon (top-right) → **New repository**.
3. Name it `clearmeadow-clinic` (or any name you like).
4. Leave it **Public** (or Private—both work with Vercel!), and do **not** check "Add a README".
5. Click **Create repository**.
6. Open your **Terminal** app on Mac and run these commands one line at a time (replace `YOUR-USERNAME` with your real GitHub username):

```bash
cd /Users/kanchansharma/Desktop/clearmeadow-clinic
git init
git add .
git commit -m "Initial commit: Clearmeadow Clinic website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/clearmeadow-clinic.git
git push -u origin main
```

> **Note:** Our `.gitignore` file automatically prevents `.env`, `.env.local`, and `node_modules/` from ever being uploaded to GitHub.

---

## Step 5: Deploy on Vercel (With Automatic Deployments!)

Vercel builds your website in the cloud and gives you a free live `https://` link.

1. Go to **https://vercel.com** and click **Sign Up → Continue with GitHub**.
2. Click **Add New… → Project**.
3. Find your `clearmeadow-clinic` repository and click **Import**.
4. Vercel automatically detects **Vite** (thanks to our `vercel.json` file):
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Before clicking Deploy, expand **Environment Variables** and add these **two** entries:
   - Name: `VITE_WEB3FORMS_ACCESS_KEY` → Value: *(your Web3Forms access key)*
   - Name: `VITE_GA_MEASUREMENT_ID` → Value: *(your `G-...` Measurement ID)*
6. Click **Deploy**.
7. Wait about 30–60 seconds. Vercel will show your live website link (like `https://clearmeadow-clinic.vercel.app`)!

---

## Step 6: Test Everything Live

1. Open your new Vercel link on both your **computer** and your **phone**.
2. Scroll through every section and try the mobile menu.
3. Click a **Book a Visit** button—it should smoothly scroll to the contact form.
4. Submit a **test message** in the contact form and check your email inbox (also check Spam the first time!).
5. Open **Google Analytics 4 → Reports → Realtime** to see your visit show up live!

---

## How Automatic Deployment Works From Now On

Whenever you edit your website later, just run:

```bash
cd /Users/kanchansharma/Desktop/clearmeadow-clinic
git add .
git commit -m "Describe your update"
git push
```

Every time you run `git push`, **Vercel automatically detects the change, rebuilds your website, and updates the live link within ~1 minute.** You don't have to touch Vercel again!

---

## Optional: Previewing the Website on Your Own Mac

Node.js is not currently installed on your Mac. You **do not need** Node.js to deploy on Vercel (Vercel installs & builds everything automatically in the cloud!).

If you want to preview edits locally before pushing to GitHub:
1. Download the free **LTS** version of Node.js from **https://nodejs.org** and run the installer.
2. Then in Terminal:
   ```bash
   cd /Users/kanchansharma/Desktop/clearmeadow-clinic
   cp .env.example .env.local
   # Open .env.local and add your two keys
   npm install
   npm run dev
   ```
3. Open the local link printed in Terminal (usually `http://localhost:5173`).

---

## Keeping Keys Safe (Quick Checklist)

- Never paste your Web3Forms key or GA4 ID directly inside `.jsx` files.
- Never upload `.env` or `.env.local` to GitHub (`.gitignore` already blocks them).
- Always manage live keys inside **Vercel → Project Settings → Environment Variables**.
- If you ever change an environment variable in Vercel, go to **Deployments → ⋮ → Redeploy** so the new value takes effect.
