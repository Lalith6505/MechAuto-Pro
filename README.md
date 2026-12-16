# MechAuto Pro Website & Privacy Policy (`docs/`)

Static product landing page and Play Console-compliant Privacy Policy for **MechAuto Pro** (`com.sisaara.mechautopro`).

## Files
- `index.html` — Responsive product website showcasing all 4 engineering workbenches, live interface screenshots, and zero-data privacy guarantee.
- `privacy-policy.html` — Official Privacy Policy for Google Play Console Data Safety compliance.
- `privacy.html` — Redirect alias to `privacy-policy.html`.
- `terms.html` — Terms of Use & Engineering Disclaimer.
- `.nojekyll` — Ensures clean static asset serving on GitHub Pages.

## Quick Hosting (GitHub Pages)
1. Push the `MechAutoPro` repository (or the contents of `docs/`) to GitHub.
2. Open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → Branch `main` → Folder `/docs`.
4. Use the resulting HTTPS URLs in Google Play Console:
   - **Store Website / App Support URL:** `https://<username>.github.io/<repo>/`
   - **Privacy Policy URL:** `https://<username>.github.io/<repo>/privacy-policy.html`
