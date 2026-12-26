# advith.me

My personal site: one static page, served by Caddy on Railway.

- `public/index.html` holds the text and links.
- `public/style.css` holds the layout.
- `public/images` and `public/fonts` hold everything the page loads, so nothing depends on another host.

Railway builds the `Dockerfile` and deploys on every push to `master`.

To preview it locally: `python3 -m http.server -d public 8000`

The site that lived here before is in the git history, at commit `9aaf7d2`.
