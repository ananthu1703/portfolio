# Portfolio

My personal website. It covers my work, experience and the AI projects I've built.

Live at https://portfolio.ananthakrishnan-a.workers.dev

It's a plain static site styled with Tailwind CSS, with no framework, and it's hosted on Cloudflare.

## Running it locally

```
npm install
npm run dev
```

`npm run dev` watches `src/input.css` and rebuilds `styles.css` while you edit. Open `index.html` in a browser to see the page.

## Publishing

```
npm run deploy
```

This builds the CSS, copies the site into `dist/` and uploads it to Cloudflare. It needs Node 20 or newer and a logged-in Wrangler (`npx wrangler login`).

## Files

- `index.html` has all the page content
- `src/input.css` is the Tailwind source, and `styles.css` is the built output
- `main.js` handles the Kerala clock and the fade-in on scroll
- `assets/` holds the photo
- `wrangler.jsonc` is the Cloudflare config
