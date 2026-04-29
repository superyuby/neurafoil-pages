# NeuraFOIL Pages

Static public pages for the NeuraFOIL iOS app.

## Pages

- `index.html` - basic landing page
- `privacy.html` - App Store privacy policy URL
- `support.html` - App Store support URL

## Before Publishing

Replace the placeholder support email in `support.html`:

```html
YOUR_EMAIL@example.com
```

## GitHub Pages

After pushing this repository to GitHub:

1. Open the repository on GitHub.
2. Go to Settings -> Pages.
3. Set the source to `Deploy from a branch`.
4. Choose the `main` branch and `/root`.
5. Save.

The URLs will look like:

```text
https://YOUR_GITHUB_USERNAME.github.io/REPOSITORY_NAME/privacy.html
https://YOUR_GITHUB_USERNAME.github.io/REPOSITORY_NAME/support.html
```
