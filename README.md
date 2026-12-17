# YOHIRA Website

## Open a browser preview

- **Quick browser preview:** [https://html-preview.github.io/?url=https://github.com/aideveloper-X/yohira-website/blob/main/index.html](https://html-preview.github.io/?url=https://github.com/aideveloper-X/yohira-website/blob/main/index.html) (uses a third-party HTML preview service).
- **Permanent GitHub Pages URL:** https://aideveloper-x.github.io/yohira-website/ (available after enabling GitHub Pages in Settings → Pages, using `main` and `/ (root)`).

Responsive bilingual (Japanese / English) business website for **YOHIRA**, an independent sole proprietorship based in Japan.

## Included
- Bootstrap 5 responsive layout
- Japanese default language with English toggle
- Premium dark navy / emerald visual system
- Software development, AI, automation, web and IT outsourcing service sections
- Contact form that opens an email draft (does not transmit or store submissions)
- SEO metadata, Open Graph, JSON-LD, sitemap, robots.txt, favicon and 404 page
- Custom SVG SVG hero artwork (optimized and lightweight)

## Run locally on macOS (Apple Silicon) with VS Code
1. Clone or download this repository.
2. Open the folder in VS Code.
3. Install the **Live Server** extension, then open `index.html` with Live Server.

Or run `python3 -m http.server 5500` and visit http://localhost:5500.

## Before going live
1. Confirm `hello@yohira.tokyo` exists and can receive mail; change it in `index.html` and `assets/js/main.js` if needed.
2. Configure HTTPS for `https://yohira.tokyo`.
3. Update canonical URL, Open Graph metadata and sitemap if the domain changes.
4. The contact form uses `mailto:`; it opens the visitor's email application and does not send messages server-side. Use a secure endpoint or trusted form provider for direct submissions.
5. Publish a privacy policy before collecting personal information at scale.
6. Service examples are capability descriptions, not client case studies.

## GitHub Pages
In repository Settings → Pages, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save. Connect `yohira.tokyo` only after DNS records are configured.
