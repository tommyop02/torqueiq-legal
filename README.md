# torqueiq-legal

Public site hosting the Privacy Policy and Terms of Service for the [TorqueIQ](https://torqueiq.app) iOS app.

Served via GitHub Pages from the `main` branch using the Cayman theme.

URLs:

- `https://tommyop02.github.io/torqueiq-legal/` — landing
- `https://tommyop02.github.io/torqueiq-legal/privacy` — Privacy Policy
- `https://tommyop02.github.io/torqueiq-legal/terms` — Terms of Service

These URLs are also linked from inside the app (Profile → About) and submitted to the App Store as the required privacy + EULA links.

## Updating

The canonical source lives in the main TorqueIQ repo under `legal/`. When updating:

1. Edit `legal/PRIVACY_POLICY.md` / `legal/TERMS_OF_SERVICE.md` in the main repo
2. Copy the changes here as `privacy.md` / `terms.md`
3. Bump the "Last updated" date at the top of each file
4. Commit + push — GitHub Pages rebuilds automatically within ~30 seconds
