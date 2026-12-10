# Damilola Ayedogbon: Portfolio

Personal portfolio of Ayedogbon Damilola, Computer Science student at LASUSTECH and web developer in Lagos, Nigeria.

**Live:** https://xd-dammy.github.io/Damizzy/now.html

## Projects featured

| Project | Link |
|---|---|
| XD Arcade (gaming hub, 25+ games, PWA) | https://xdarcade-one.vercel.app/index.html |
| Private Chat (messenger, no phone number needed) | https://private-chatbox-kohl.vercel.app/app.html |
| HoneyBliss Creations (client store, in progress) | https://xd-dammy.github.io/zabby/check.html |
| This portfolio | https://xd-dammy.github.io/Damizzy/now.html |

## What's in this folder

| File | Purpose |
|---|---|
| `now.html` | The portfolio itself (HTML, CSS and JS in one file) |
| `index.html` | Redirects the site root to `now.html` |
| `404.html` | Page shown for broken links on GitHub Pages |
| `favicon.svg` | Browser tab icon |
| `og.png` | Preview image shown when the link is shared (WhatsApp, X, etc.) |
| `robots.txt`, `sitemap.xml` | Help search engines find and index the page |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `previews/` | Screenshots shown on the project cards |

## Still to add

1. **Profile photo:** save it as `damilola.jpeg` in this folder. Until then the sidebar shows the letters "AD".
2. **Project screenshots** in `previews/` (landscape, about 1280x800):
   - `xdarcade.jpg`
   - `honeybliss.jpg`
   - `portfolio.jpg`
   - `privatechat.jpg` is already included.

Cards without a screenshot show a styled placeholder, so nothing looks broken in the meantime.

## Deploying to GitHub Pages

1. Upload everything in this folder to the root of the `Damizzy` repository (replace the old files).
2. In the repository go to Settings, then Pages, and make sure it deploys from the main branch.
3. Visit https://xd-dammy.github.io/Damizzy/now.html and hard refresh to see the update.

## Editing

- **Text and projects:** edit `now.html`. Each project is one `<a class="pcard">` block in the Projects section.
- **Typing effect:** the role titles are in the `roles` array near the bottom of the file. The bio and About text type themselves automatically.
- **Contact form:** it posts to Formspree (`mzdwqeeo`). Change the form ID in the script if you create a new form.
- **Colours:** the CSS variables at the top of the `<style>` block.

## Built with

HTML, CSS and vanilla JavaScript (canvas dot background, scroll reveals, typing effect). Fonts: Space Grotesk and JetBrains Mono. Icons: Font Awesome.

&copy; 2026 Ayedogbon Damilola
