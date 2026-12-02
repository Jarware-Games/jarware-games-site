# Jarware Games site

The Jarware Games website, served by GitHub Pages from the root of the `main` branch.

It is plain static HTML and CSS with no build step:

- `index.html`: the page (games list, contact links in the footer)
- `privacy.html`: privacy page, linked from the footer
- `style.css`: styles
- `favicon.png`: site icon (the full Jarware jar, 4x scale)
- `assets/jar.png`: header logo, one 40x44 frame of the jar
- `assets/lost-causeway.png`: Lost Causeway title screen (Debug lab button painted out)
- `assets/goblaster.jpg`: GoBlaster's Steam header capsule (460x215), saved locally so the page makes no requests to Steam

The jar art comes from `GoBlaster2/assets/imgs/jar_splash.png` (a 6x5 sheet at 3x scale), cut into frames and reduced to native 1x size.

Both pages load the Cloudflare Web Analytics beacon just before `</body>`. Add it to any new page, and update `privacy.html` if you add other third-party scripts or embeds.

To preview locally, open `index.html` in a browser. To update the live site, push to `main`.
