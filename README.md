# Car Cleaning Check-in

A single-page mobile web app for a car cleaner to post a daily check-in (Sunday to Saturday).
The cleaner picks the day from a dropdown, ticks the cleaning tasks, adds an optional note, and
sends the message to the owner by WhatsApp or SMS. No login, backend, or build step.

## Files
- `index.html`: the whole app (HTML, CSS and JavaScript in one file)

## Run locally
Open `index.html` in a browser.

## Host free on GitHub Pages
1. Create a new repository and upload `index.html` and `README.md`.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute, your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Pre-fill the owner's number
Add `?to=` and the number with country code to the link:

    https://<your-username>.github.io/<repo-name>/?to=919876543210

The number is saved on the cleaner's phone the first time the link is opened.

## Customize
- Cleaning tasks: edit the `TASKS` array near the top of the script in `index.html`.
- Default country code: the `num()` function adds `91` to 10-digit numbers. Change it for other countries.

## Notes
- The "sent" ticks are stored in the browser's localStorage, so they exist only on the cleaner's phone.
- The WhatsApp or SMS chat is the record of check-ins.
