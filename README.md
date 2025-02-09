# Digital Footprint Checkup



Part of a checklist that includes passwords, old accounts and photos. This repo is a Hugo shortcodes for people tidying their online presence, with the ai and deepfake detector widget on the page.

> Small and still changing.

## Setup

1. Install Hugo (extended not required).
2. Set `faceseekRef` in `hugo.toml`.
3. `hugo server`

```bash
hugo server
```

## The embed code

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Good to know

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

Removal requests go to the sites that host the images.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## See also

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

## License

MIT
