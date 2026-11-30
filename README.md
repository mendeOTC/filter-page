# Filter page

The approval page and update file for the Filter app, served by GitHub Pages.

- `approve.html` – opened from a WhatsApp request; the PIN holder types the Filter PIN on their own phone to approve or decline. The PIN never leaves that page.
- `update.json` and `Filter-<version>.apk` – where the app looks for its updates. Updates only install if they are signed with the app's own key.

The app's code is kept in a separate private repository.

Published at https://mendeotc.github.io/filter-page/ (repository name must stay lowercase: filter-page)
