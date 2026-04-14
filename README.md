# OptionsIQ — Deploy to Vercel (Free, ~5 minutes)

## Why this is needed
Browsers block direct calls to api.anthropic.com (CORS policy).
This project adds a tiny Vercel Edge Function that proxies requests server-side.

---

## STEP 1 — Get a free Anthropic API Key
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Click "API Keys" → "Create Key"
4. Copy the key (starts with `sk-ant-...`)

---

## STEP 2 — Upload this project to GitHub
1. Go to https://github.com and create a free account if needed
2. Click the "+" → "New repository"
3. Name it `optionsiq`, set to Public, click "Create repository"
4. Upload all files from this folder:
   - api/analyze.js
   - public/index.html
   - vercel.json
   - package.json

   Easiest way: Click "uploading an existing file" on the GitHub page,
   drag and drop ALL files/folders, then click "Commit changes"

---

## STEP 3 — Deploy to Vercel (free)
1. Go to https://vercel.com and sign up with your GitHub account
2. Click "Add New Project"
3. Select your `optionsiq` repository → click "Import"
4. Under "Build & Output Settings":
   - Framework Preset: **Other**
   - Output Directory: **public**
5. Click "Environment Variables" and add:
   - Name:  ANTHROPIC_API_KEY
   - Value: (paste your sk-ant-... key)
6. Click "Deploy"

Done! Vercel gives you a live URL like:
  https://optionsiq-yourname.vercel.app

---

## STEP 4 — Use it
Open your Vercel URL, type any US ticker (SOFI, TSLA, SPY, etc.) and hit Analyze.

---

## Troubleshooting
- "Function error": Check your API key is correct in Vercel → Settings → Environment Variables
- "No JSON found": Try a different ticker, sometimes the model needs a retry
- Redeploy after changing env vars: Vercel → Deployments → Redeploy

---

## Cost
- Vercel hosting: FREE (hobby plan)
- Anthropic API: ~$0.001 per analysis (Haiku model is very cheap)
  $5 credit = roughly 5,000 analyses
