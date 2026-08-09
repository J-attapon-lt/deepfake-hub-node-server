# deepfake-hub-node-server

**Version 0.1.0** | Written for a real page, kept deliberately small.

What deepfakes are, how to spot them, and a detector you can try on any image.

### In this version

- Express server with the face search widget and ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- EJS templates
- Per-route widget choice
- Docker file

### Run

1. `npm install`
2. `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

For searching beyond your own collection there is the FaceSeek API (https://www.faceseek.online/resources#api). Read its terms first.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
