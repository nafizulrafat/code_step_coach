# Code Step Coach: how to put it on your own website

This folder is a full website. `index.html` is the app. The small server file keeps your AI key secret.

## What works without any setup
- Python running and visualizing (Picture, Charts, Variables)
- Built-in error explanations and practice problems for Python

## What needs the AI
- Lesson ("Solve it with me"), the Coach, screenshot reading, and running other languages (C, C++, Java, JavaScript and more)

The AI needs an **Anthropic API key**. Get one at https://console.anthropic.com. You pay per use, so set a monthly spending limit there.

---

## Option A: Vercel (recommended, free plan works)
1. Make a free account at https://vercel.com (sign in with GitHub).
2. Put this folder in a GitHub repository (upload all the files, keeping the `api` folder).
3. In Vercel: **Add New → Project →** pick that repository → **Deploy**.
4. Go to **Project → Settings → Environment Variables** and add:
   - `ANTHROPIC_API_KEY` = your key (starts with `sk-ant-`)
   - (optional) `ACCESS_CODE` = a password, so only your friends or students can use your AI credits
5. Click **Redeploy**. Open your site. The top bar should say **AI ready**.

If you set `ACCESS_CODE`, each user opens **Settings** and types the code once.

## Option B: Netlify
1. Make a free account at https://netlify.com.
2. Put this folder in a GitHub repository, then **Add new site → Import from Git**. The `netlify.toml` file already sets everything up.
3. In **Site configuration → Environment variables**, add `ANTHROPIC_API_KEY` (and optionally `ACCESS_CODE`).
4. Redeploy.

## Option C: Only static hosting (GitHub Pages and similar)
Upload just `index.html`. Python visualizing works. For the AI, open **Settings** and paste your own API key. It is saved only in that browser. **Don't do this on a shared computer, and never share a page that has your key in it.**

## Important
- Never put your API key inside `index.html` or anywhere on GitHub.
- A public site with no `ACCESS_CODE` lets anyone use your AI credits. Add an access code or a spending limit.
- Optional: set `MODEL` to choose a different Claude model (default `claude-sonnet-5-5`).

---

## Bangla (Banglish) shongkhepe
1. Vercel e free account kholo, ei folder ta GitHub e upload kore Vercel e import koro.
2. Settings → Environment Variables e `ANTHROPIC_API_KEY` dao (console.anthropic.com theke key nibe).
3. Chaile `ACCESS_CODE` dao, jate shudhu tumi ar tomar bondhura use korte pare.
4. Redeploy koro. Upore "AI ready" dekhale shob kaj korbe.

Key kokhono `index.html` e ba GitHub e rakhbe na.
