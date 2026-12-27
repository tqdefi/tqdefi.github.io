# teacherspet.app Static Website

Self-contained static site for **Teacher's Pet** (`teacherspet.app`), built directly from Luna's LOCKED v2 spec (`docs/website-teacherspet-app-ux.md`).

## Deployable Output Folder

`website/` is **directly deployable** to GitHub Pages (with `CNAME`, folder-routed pages, `404.html`, and self-contained `assets/`).

### Routes
- `/` (`website/index.html`)
- `/mailmojis/` (`website/mailmojis/index.html`)
- `/loop/` (`website/loop/index.html`)
- `/roadmap/` (`website/roadmap/index.html`)
- `/privacy/` (`website/privacy/index.html`)
- `/404.html` (`website/404.html`)
- `/CNAME` (`teacherspet.app`)

## Syncing the 82-Subject Explorer

The interactive 82-subject explorer on `/mailmojis/` is sourced directly from the Expo app's canonical catalog (`src/features/mailmoji/catalog/subjects.ts`):

```bash
node scripts/sync-website-subjects.mjs
```

This regenerates `website/assets/subjects-data.js`.

## Configuring the Early Access Waitlist Form

Open `website/assets/app.js` and set the single constant at the top of the file:

```js
const WAITLIST_ENDPOINT = "https://formspree.io/f/your-form-id";
```

- When `WAITLIST_ENDPOINT` is empty (`""`), the form performs client-side validation + honeypot spam protection and displays the warm confirmation state locally without making any network request.
- When set to a Formspree, Buttondown, or custom JSON endpoint, it sends a `POST` request with `{ email, role, source }` and displays clean success or error feedback.

## Local Preview

```bash
python3 -m http.server 8080 --directory website
```

Then open `http://localhost:8080/`.
