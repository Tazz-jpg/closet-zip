closet.zip
A personal AI wardrobe and outfit curator. Photograph your clothes, define your vibe, and let the app build outfits you haven't worn yet.

What it does
- Style profile — describe your style with adjectives and reference images. The AI extracts a "vibe brief" and uses it every time.
- Wardrobe — photograph clothing items, auto-tag them with a vision model, and build a local photo library.
- Outfit generator — builds 3 new combinations from your actual wardrobe, ranked against your style profile and occasion.
- Saved outfits — keep the ones you like.
- Shopping helper — paste a product link or description with a budget and location, and get a yes/no verdict based on your wardrobe and style.
- Backup — export and import everything as JSON.

Tech
- Single-file PWA (Progressive Web App)
- No server, no framework, no build step
- All data stored locally in IndexedDB
- AI via [Groq](https://console.groq.com) free tier
- Hosted on GitHub Pages

Run it locally
1. Clone the repo.
2. Serve the folder with any static server, e.g. `python3 -m http.server`.
3. Open `http://localhost:8000` in a browser.
For iPhone: deploy to GitHub Pages, open the URL in Safari, and **Add to Home Screen**. Open from the home screen icon — not a bookmark — so data persists and notifications/camera work properly.

Setup
On first launch the app asks for a free Groq API key:
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up (no card required)
3. API Keys → Create Key**
4. Paste it into the app

The key is stored in `localStorage` and only needs to be entered once per device.

Files
- index.html
- manifest.json
- sw.js


Privacy
Everything stays on your device. Photos, outfits, and your style profile never leave your browser's local storage. The only network request is to the Groq API when you generate outfits or auto-tag items.

License
MIT — see [LICENSE](LICENSE).
