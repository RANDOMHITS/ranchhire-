# RanchHire.com — Deployment Guide

## Deploy to Vercel (Free) in 5 Minutes

### Option A: GitHub → Vercel (Recommended)

1. Create a free account at https://github.com
2. Create a new repository called `ranchhire`
3. Upload all these files to the repository
4. Go to https://vercel.com → Sign up with GitHub
5. Click "Add New Project" → Import your `ranchhire` repo
6. Leave all settings as default → Click **Deploy**
7. Your site is live at `yourproject.vercel.app` in ~2 minutes!

### Option B: Vercel CLI (No GitHub needed)

1. Install Node.js from https://nodejs.org
2. Open Terminal / Command Prompt in this folder
3. Run:
   npm install -g vercel
   vercel
4. Follow the prompts — done!

---

## Connect Your Own Domain

1. In Vercel dashboard → your project → **Settings → Domains**
2. Type your domain (e.g. `ranchhire.com`) → Add
3. Vercel gives you DNS records to add
4. Log into your domain registrar (GoDaddy, Namecheap, etc.)
5. Add the DNS records Vercel provides
6. Wait 5–30 minutes → your site is live at your domain!

---

## Local Development

  npm install
  npm start

Opens at http://localhost:3000

## Build for Production

  npm run build

Creates an optimized `build/` folder ready to upload anywhere.

---

## Google Sheets Sync

Already configured with your Apps Script URL.
Go to Admin → 🟢 Google Sheets → Test Connection → Sync!

Admin password: ranchhire2024
