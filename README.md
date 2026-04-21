# TEWW CMS — Standalone Dashboard

A client-side CMS dashboard for managing Third Eye Worldwide content. 100% static — no backend, no database, no build step. Content is stored in `cms-data.json` and edited in the browser (persisted via localStorage).

## What's in this folder

```
cms-dist/
├── index.html         # Entry point — open this
├── dashboard.css      # Styling (light + dark themes)
├── dashboard.js       # CRUD logic, icon picker, undo/redo, import/export
├── cms-data.json      # Canonical content — defaults loaded on first visit
├── logo.svg           # Light-theme logo
├── logo-light.svg     # Dark-theme logo
├── Dockerfile         # Optional — one-command VPS deploy
├── nginx.conf         # Optional — production nginx config
└── README.md          # This file
```

Total size: under 200 KB (fonts and icons pulled from Google Fonts / unpkg CDN).

## Deploy in 30 seconds

### Option A — Any web server (simplest)

Upload the entire `cms-dist/` folder to your VPS and point any web server at it:

**nginx:**
```nginx
server {
    listen 80;
    server_name cms.yourdomain.com;
    root /var/www/cms-dist;
    index index.html;
}
```

**Apache:**
```apache
<VirtualHost *:80>
    ServerName cms.yourdomain.com
    DocumentRoot /var/www/cms-dist
</VirtualHost>
```

**Caddy (one-liner):**
```
cms.yourdomain.com {
    root * /var/www/cms-dist
    file_server
}
```

**Python (quick test):**
```bash
cd cms-dist
python3 -m http.server 8080
# Visit http://your-server-ip:8080
```

### Option B — Docker (included)

```bash
cd cms-dist
docker build -t teww-cms .
docker run -d -p 8080:80 --name teww-cms teww-cms
# Visit http://your-server-ip:8080
```

### Option C — Static hosts (zero config)

Drag `cms-dist/` into:
- **Netlify** — `netlify deploy --dir=cms-dist --prod`
- **Vercel** — `vercel --prod cms-dist`
- **Cloudflare Pages** — upload via dashboard
- **GitHub Pages** — push to a repo, enable Pages

## First-time setup

1. Open the deployed URL in your browser
2. The dashboard loads `cms-data.json` as defaults
3. Edit content — changes save automatically to your browser's localStorage
4. Click **Export** to download the updated `cms-data.json`
5. Replace `cms-data.json` on the server with the exported file to persist across browsers

> localStorage is per-browser. If multiple people edit, coordinate via the Export / Import buttons.

## Features

- **CRUD** for all content types: programs, blog posts, stories, volunteer roles, FAQs, team & board, photos, podcasts, videos, donation tiers, site settings, home page
- **Icon picker** with 70+ Phosphor icons (searchable)
- **Undo / Redo** (Ctrl+Z / Ctrl+Y), 30 steps of history
- **Autosave** to localStorage (400ms debounce)
- **Import / Export** full content as JSON
- **Light + Dark themes** — toggle in topbar
- **Search** within any collection
- **Reorder / Duplicate / Delete** any item
- **Reset to defaults** restores from `cms-data.json`

## Publishing changes to a live site

The **Publish** button POSTs the current JSON to `/api/save-cms-data`. If that endpoint doesn't exist (which is the case here), it gracefully falls back to downloading the JSON so you can commit / upload manually.

To wire up auto-publish later, add a serverless function or simple Node.js endpoint that:
1. Accepts POST of JSON body
2. Writes to `cms-data.json` (or commits to a git repo)
3. Triggers a site redeploy

## Security note

This dashboard has **no authentication**. Anyone with the URL can edit content (though edits are only local to their browser until they export). For public deployment, protect the folder with:

**nginx basic auth:**
```nginx
location / {
    auth_basic "CMS";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```
(Create `.htpasswd` with `htpasswd -c /etc/nginx/.htpasswd yourusername`)

Or put it behind Cloudflare Access, Tailscale, or a VPN.

## Browser support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge). Requires `fetch`, `localStorage`, and CSS Grid — all universally supported since 2017.
