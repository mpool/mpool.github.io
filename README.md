# mpool.github.io

Public homepage, privacy policy, and terms of service for **mpool**, a private developer
tool that signs in with Google. Google's OAuth consent screen requires these three URLs,
and the domain must be verified in Google Search Console.

| Page             | URL                                    | File           |
| ---------------- | -------------------------------------- | -------------- |
| Homepage         | https://mpool.github.io/               | `index.html`   |
| Privacy Policy   | https://mpool.github.io/privacy.html   | `privacy.html` |
| Terms of Service | https://mpool.github.io/terms.html     | `terms.html`   |

## How it is served

GitHub Pages publishes the root of the `main` branch. Every push to `main` goes live within
a minute or two. `.nojekyll` turns off Jekyll processing, so the HTML is served exactly as
written. All three pages share `style.css`, which follows the visitor's light or dark setting.

## Editing

- The app name on the homepage must match the app name on the Google OAuth consent screen.
- If you change what the app does with Google data, update `privacy.html`, change its
  effective date, and keep the Limited Use statement.
- Preview locally with any static server, for example `python -m http.server`, then open
  http://localhost:8000.

## Contact

Open an issue at https://github.com/mpool/mpool.github.io/issues.
