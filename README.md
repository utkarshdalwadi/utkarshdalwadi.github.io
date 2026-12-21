# utkarshdalwadi.github.io

Public pages for apps: support, privacy policies and other store links. Served by GitHub Pages from the `main` branch.

## Structure

```
index.html              List of apps (no policy text here)
assets/site.css         Shared style for every page (light and dark)
404.html                Not-found page
<app>/index.html        The app's page: what it is, support, links
<app>/privacy/index.html The app's privacy policy
```

Each app owns its folder, so its URLs never change when another app is added:

- Naplio: https://utkarshdalwadi.github.io/naplio/ and https://utkarshdalwadi.github.io/naplio/privacy/

## Adding an app

1. Copy `naplio/` to `<app>/` (lowercase, no spaces) and rewrite both pages.
2. Add a card for it in `index.html`.
3. Use `https://utkarshdalwadi.github.io/<app>/privacy/` as the privacy policy URL in Google Play and App Store Connect.

## Changing a policy

Edit the app's `privacy/index.html`, update its effective date, and keep the app repository's copy in step (Naplio: `privacy-policy/index.html`). `.nojekyll` makes Pages serve the files as they are.
