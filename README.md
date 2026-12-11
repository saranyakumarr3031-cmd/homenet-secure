# HomeNet Secure

A responsive, frontend-only home network security checklist and awareness platform built with React, Vite, React Router and Lucide icons. Data is stored locally in the browser using LocalStorage.

## Run locally

1. Install Node.js (LTS recommended).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.

## Production build

Run `npm run build`. The production site is generated in `dist/`.

## GitHub

Create an empty GitHub repository, then run:

```bash
git init
git add .
git commit -m "Initial HomeNet Secure project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Render Static Site

1. In Render, choose **New → Static Site** and connect this repository.
2. Root Directory: leave blank.
3. Build Command: `npm install && npm run build`.
4. Publish Directory: `dist`.
5. No start command is needed. The included `render.yaml` configures SPA rewrites.

## Privacy and safety

This app stores checklist entries and device inventory in the current browser only. Evidence attachments are held in browser memory/LocalStorage when possible; avoid uploading screenshots containing passwords, Wi-Fi keys, public IP addresses, or other secrets. Never enter actual router administrator passwords into this app. It does not scan networks or verify device security automatically; users record their own review findings.
