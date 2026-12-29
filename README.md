# Bilal Service Center — static backup (emergency mirror)

Static mirror of the live website **https://bilal-auto-care-hub.lovable.app/** (the Lovable site of مركز بلال لخدمة وصيانة السيارات).

- Snapshot taken: **29 December 2026**
- 15 pages, all CSS/JS, all images and icons, sitemap, robots.txt, manifest, 404 page.
- Rendered output verified page by page against the live site on a mobile viewport (identical text, identical pixel screenshots, no broken images, no missing assets).

## Structure

- `/index.html` — home
- `/services/…` — services index + one page per service (quick, oil, tuning, overhaul, electrical, suspension, diagnosis, transmission)
- `/book/…` — booking pages (they open WhatsApp with a prefilled message; there is no server-side booking)
- `/contact`, `/follow`
- `/assets/…` — CSS, JS and all photos
- `/icons/`, `/favicon.v2.*`, `/manifest.webmanifest` — app icons and PWA manifest
- `404.html` — error page

## Deploying this backup elsewhere

It is a plain static site with root-relative paths, so it must be served from a **domain root** (or any static host that serves a folder as site root), not from a subfolder.

- GitHub Pages (this repo, `main` branch, root folder) — https://bilalservicecenter.github.io/
- Any static host: upload the contents of this folder as-is (Netlify, Cloudflare Pages, Vercel, surge.sh, or classic shared hosting).

## Notes

- The original site lives on Lovable and is untouched by this backup.
- The booking pages submit nothing themselves; they open WhatsApp with a pre-written message.
- Google Analytics and Lovable's visit counter scripts are included exactly as on the original.
