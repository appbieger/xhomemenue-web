# XHome Menue website

Static landing page for the XHome Menue macOS app, live at https://xhomemenue.com. App repository: https://github.com/appbieger/xhomemenue-app

- Every push to `main` goes live immediately (`.github/workflows/static.yml`). There is no staging and there are no automated tests, so check the changed pages in the browser at desktop and mobile width before pushing.
- Push to `main` directly, without pull requests.
- The workflow publishes the whole repository, including this file. Never commit anything private.
- The pages use `css/site.css`. The Tailwind files in `css/` aren't linked from any page.
- When the app's features, permissions, or data use change, check `index.html` and `datenschutz.html` too.
