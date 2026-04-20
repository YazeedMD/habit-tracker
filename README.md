# Habit Garden

Habit Garden is a small habit tracker built with plain HTML, CSS, and JavaScript.
It is installable as a Progressive Web App (PWA) and works offline once served over `https` or `localhost`.

## Files

- `index.html` - app UI and logic
- `manifest.json` - install metadata for phones and browsers
- `sw.js` - offline cache service worker
- `icon.svg` - app icon
- `.nojekyll` - GitHub Pages compatibility file
- `netlify.toml` - Netlify deploy settings
- `vercel.json` - Vercel deploy settings

## Fastest Deploy Options

### GitHub Pages

1. Create a new GitHub repository.
2. Upload every file from this folder to the repository root.
3. In GitHub, open `Settings` -> `Pages`.
4. Under `Build and deployment`, choose:
   - `Source`: `Deploy from a branch`
   - `Branch`: `main` and `/ (root)`
5. Save and wait for the site URL to appear.

### Netlify

1. Open Netlify and create a new site.
2. Drag this entire folder into the Netlify deploy area.
3. Wait for the site URL.

### Vercel

1. Create a new Vercel project.
2. Upload this folder or import a repo containing it.
3. Use the default static deployment settings.

## Install On Phone

After the app is hosted:

### iPhone

1. Open the hosted URL in Safari.
2. Tap `Share`.
3. Tap `Add to Home Screen`.

### Android

1. Open the hosted URL in Chrome.
2. Tap the browser menu.
3. Tap `Install app` or `Add to Home screen`.

## Notes

- Opening `index.html` directly from your file system will not enable install or offline PWA behavior.
- The app stores habit data in browser local storage, so each browser/device keeps its own copy.
