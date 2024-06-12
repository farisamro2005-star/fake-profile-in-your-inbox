# Security Awareness Training: static HTML page

## Use it when

You run a site for company staff and want a face search or detector right on the page: Phishing often comes from a profile with a stolen face. Staff can check it.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Quick start

- Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

You can try a hosted face search without installing anything in this Hugging Face Space: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Work in progress; see the roadmap.
