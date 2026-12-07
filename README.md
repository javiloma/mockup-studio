# Mockup Studio: website files

This folder is a complete static website with no build step and no server code. Upload it as it is to any static host.

```
index.html          the app
favicon.svg         tab icon
og-image.jpg        preview image shown when the link is shared
lib/                three.js and mp4-muxer, bundled (nothing loads from a CDN)
models/*.glb        the six device models
models/screen.jpg   the default screen picture
```

## Put it online

Pick one host:

- **Netlify:** go to app.netlify.com/drop and drag this folder onto the page. You get a live https link straight away.
- **Vercel:** run `npx vercel` inside this folder, or import it from a Git repo.
- **Cloudflare Pages:** create a project, choose "Upload assets", then upload this folder.
- **GitHub Pages:** push the folder to a repo, then turn on Pages under Settings → Pages.
- **Your own server:** copy the folder into the web root. Any server that serves static files works.

## Requirements

- **HTTPS.** Video export (MP4) uses the browser's WebCodecs API, which only works on secure pages. Every host above gives you https. For local testing, `http://localhost` also counts as secure.
- **A web server, even for local testing.** Opening `index.html` by double-clicking it won't work, because browsers block modules from `file://`. Run `npx serve` or `python3 -m http.server` in this folder and open the address it prints.
- **The `.glb` files must be reachable.** Most hosts serve them without any setup. If a device stays on a spinner, add the MIME type `model/gltf-binary` for `.glb`.

## Good to know

- Everything runs in the visitor's browser. Uploaded media and projects never leave their computer.
- Projects save themselves in that browser. Visitors can move a mockup to another computer with **Save project** (⌘S) and **Open project** (⌘O).
- Exports download as normal files.
- The interface font is Geist, loaded from Google Fonts. If that's blocked, the system font is used.
- For faster repeat visits, you can set long cache headers on `lib/` and `models/`, since those files don't change between releases.
- To use a custom domain, add it in your host's settings. If you do, change the `og:image` tag in `index.html` to the full URL (for example `https://yourdomain.com/og-image.jpg`). Some social sites only show a share preview when the image link is absolute.
