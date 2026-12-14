# Zainab's Portfolio

My personal website. Bold colors, a splash screen, draggable stickers, and a project list you can filter and open up. Made by hand in Pune.

Live site: https://itsZainab-AI.github.io

## What's inside

- Splash screen that types out a hello (tap to skip)
- Big name hero where every letter reacts when you hover it
- Typing tagline that cycles through things I build
- Draggable stickers you can throw around the hero
- Project list with filters (Voice, Vision, Web apps) and expandable details
- Scrolling tools marquee, scroll progress bar and scroll reveals
- Cursor glow on desktop
- Dark and light theme, follows your device, plus a toggle in the nav
- Works on phones, and respects reduced motion settings

## Tech

Just one file. Plain HTML, CSS and a little vanilla JavaScript. No frameworks, no build step, no dependencies. Fonts are Bricolage Grotesque and Caveat from Google Fonts.

## Run it locally

1. Clone the repo or download it.
2. Open `index.html` in your browser.

That's it.

## Make it yours

Everything lives in `index.html`.

- **Colors:** change the values at the top of the CSS under `:root`. Dark theme is the default, light theme is in the media query right below it.
- **Projects:** copy any `<details>` block in the `#work` section. Set `data-t` to `voice`, `vision` or `web` so the filters work.
- **Tagline words:** edit the `words` list in the script near the bottom.
- **Splash message:** edit the `msg` variable in the same script.
- **Links:** update the LinkedIn and GitHub links in the `#contact` section.

## Deploy

**GitHub Pages**
1. Create a public repo named `itsZainab-AI.github.io`.
2. Upload `index.html` and this README.
3. Go to Settings, then Pages, and pick the main branch as the source.
4. Wait a minute or two and your site is live.

**Netlify**
Drag the folder with `index.html` into app.netlify.com/drop.

## Connect

- GitHub: https://github.com/itsZainab-AI
- LinkedIn: https://linkedin.com/in/zainab-shaikh-600444330

If you want to borrow the idea for your own site, go for it. Just don't copy my words, write your own.
