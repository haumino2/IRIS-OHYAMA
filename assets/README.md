# IRIS OHYAMA Vietnam Prototype

This package is a static website prototype for IRIS OHYAMA Vietnam.

## Files
- `index.html` — main prototype
- `assets/` — local images and logo

## Run locally
Option 1: open `index.html` directly in a browser.

Option 2: serve locally with Python:

```bash
cd iris-vietnam-prototype
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Vercel
1. Create a new GitHub repository and upload all files in this folder.
2. Import the repository into Vercel.
3. Since this is a static site, no framework preset or build command is required.
4. Keep the output directory empty or use the root folder.
5. Deploy.

## Deploy to Netlify
1. Zip the folder or connect the Git repository.
2. For drag-and-drop deploy, upload the full folder contents.
3. No build command is required.
4. Publish.
