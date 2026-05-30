# E2E Tests

Playwright tests in `e2e/app.spec.ts`. Run with `bun run e2e`.

- **adds a TOTP record and copies passcode and secret** — adds a record via the form, verifies the 6-digit passcode renders, and copies passcode and secret to the clipboard.
- **imports, filters, edits, deletes, persists, and exposes PWA metadata** — imports records from a file, fuzzy-filters the list, edits/deletes a record, checks persistence across reload, and verifies PWA metadata.
- **uses the requested HeroUI theme and add-record layout** — verifies HeroUI theming and the toolbar/add-record layout (sizes, radii, font sizes, spacing).
- **exports imported records as otpauth text** — imports records then exports them, asserting the otpauth URIs in the downloaded text.
- **focuses the search box on startup** — verifies the search input is focused when the app loads.
