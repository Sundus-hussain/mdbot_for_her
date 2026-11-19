# MDBot For Her — Cloudflare Pages starter

A responsive static website built with plain HTML, CSS and JavaScript. No framework or build step is required.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive styling
- `script.js` — mobile navigation and current year

## Preview locally
Open `index.html` in a browser, or run a local static server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Cloudflare Pages
1. Create a GitHub repository and upload these three files to its root.
2. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select your repository.
4. Framework preset: **None**.
5. Build command: leave blank.
6. Build output directory: `/` (or `.` if the dashboard requests a relative path).
7. Deploy.

You can also use **Direct Upload** in Cloudflare Pages if you prefer uploading the folder from your computer.

## Before publishing
1. Replace the portrait placeholder in the founder section with your real professional photo.
2. Replace the sample editorial background images with photos you own or have permission to use.
3. Add your real awards, media links, talks and blog posts. Do not publish placeholder statistics.
4. Confirm your preferred public contact email. The current `hello@mdbotforher.com` links are placeholders.
5. Confirm course details, pricing and availability before advertising classes.

## Editing
Search in `index.html` for the section names and replace the text and links. Adjust colors at the top of `styles.css` under `:root`.
