# Damilola Ayedogbon: Portfolio

Personal portfolio of Ayedogbon Damilola, Computer Science student at LASUSTECH and web developer in Lagos, Nigeria.

**Live:** https://damizzy.vercel.app/ (see "Domain" below if yours is different)

## Projects featured

| Project | Link |
|---|---|
| XD Arcade (gaming hub, 24 games incl. 3D, PWA) | https://xdarcade-one.vercel.app/index.html |
| Private Chat (messenger, no phone number needed) | https://private-chatbox-kohl.vercel.app/app.html |
| HoneyBliss Creations (client store, in progress) | https://honeyblisscreation.vercel.app |
| This portfolio | https://damizzy.vercel.app/ |

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The portfolio (HTML, CSS and JS in one file) |
| `404.html` | Page shown for broken links (Vercel serves it automatically) |
| `vercel.json` | Vercel settings: clean URLs, security headers, image caching |
| `favicon.svg` | Browser tab icon |
| `og.png` | Preview image shown when the link is shared (WhatsApp, X, etc.) |
| `robots.txt`, `sitemap.xml` | Help search engines find and index the page |
| `previews/` | Screenshots shown on the project cards |

## Publish: GitHub, then Vercel

### 1. Create the GitHub repository
1. Go to https://github.com/new
2. Name it `damizzy` (or any name), leave it **Public**, and do not tick "Add a README".
3. Click **Create repository**, then **uploading an existing file**.
4. Drag in everything from this folder (including the `previews` folder), then click **Commit changes**.

Or from a terminal inside this folder:

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/xd-dammy/damizzy.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to https://vercel.com/new and sign in with GitHub.
2. Import the `damizzy` repository.
3. Set the project name to `damizzy`. Leave **Framework Preset** as "Other" and leave the build command and output directory empty.
4. Click **Deploy**. Every future `git push` redeploys automatically.

## Domain

The canonical link, share preview and sitemap all assume the address **https://damizzy.vercel.app/**. If Vercel gives you a different address (or you add a custom domain), find and replace `https://damizzy.vercel.app/` with the real one in:

- `index.html` (the `<head>` section and the portfolio card)
- `sitemap.xml`
- `robots.txt`

## Still to add

1. **`previews/portfolio.jpg`:** a screenshot of this site once it is live (landscape, about 1280x800). Until then that card shows a styled placeholder.

Already included: `damilola.jpeg` (profile photo) and the `xdarcade.jpg`, `honeybliss.jpg` and `privatechat.jpg` previews.

## How the page behaves

- **Menu:** as soon as a visitor starts scrolling, the top links and the sidebar's contact buttons fade out and a menu button appears in the top-right corner. It holds the section links, contact icons and the "Start a conversation" button, and highlights the section being read.
- **Laptop screens:** the sidebar tightens up on short screens (about 860px tall or less) so nothing is cut off, and the content stays centred on wide monitors.
- **Loading screen:** a spinning "AD" shows while fonts and icons load (at least 0.9s, never more than 3.5s), then the page fades in and the typing starts. The code is the `#loader` block at the top of `index.html` and the "loading screen" section of the script.
- **Speed:** fonts and icons load in the background so text appears straight away, and the images are compressed (profile photo about 11 KB, each preview under 45 KB).
- **Typing effect:** the role titles are in the `roles` array near the bottom of `index.html`. The bio and About text type themselves automatically, and visitors with reduced motion turned on see plain text.
- **Contact form:** posts to Formspree (`mzdwqeeo`). Change the form ID in the script if you create a new form.
- **Colours:** the CSS variables at the top of the `<style>` block.

## Built with

HTML, CSS and vanilla JavaScript (canvas dot background, scroll reveals, typing effect). Fonts: Space Grotesk and JetBrains Mono. Icons: Font Awesome.

&copy; 2026 Ayedogbon Damilola
