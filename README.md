# Note Unlimited

Blankspace — an independent, single-file infinite whiteboard and notes app.

## Deploy

Hosted as a static Cloudflare Pages site from the `main` branch. No build command is required; `index.html` is served directly.

## Local data

Boards are stored in the browser using IndexedDB. Use Backup / Import to move boards between browsers or devices. The current app does not synchronize board data through a cloud backend.
