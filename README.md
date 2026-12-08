# Agnes Taladua's 60th Birthday Invitation

A single-page invitation. The page is `index.html`; there is nothing to build.

## Deploy on Netlify
1. Netlify: Add new site, Import an existing project, GitHub, pick this repository.
2. Leave the build command empty. Publish directory: `.`
3. Deploy. Netlify gives you the site address.

## RSVP to Google Sheet
RSVPs are posted to a Google Apps Script web app attached to the host's Google Sheet.
1. In the sheet, row 1 headings: Timestamp, Name, Contact Number, Guests.
2. Extensions, Apps Script: paste the `doPost` script, then Deploy, New deployment, Web app, Execute as Me, Who has access Anyone.
3. Copy the Web app URL and replace `PASTE_WEB_APP_URL_HERE` in `index.html`.
