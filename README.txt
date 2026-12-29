# SIHAG FARM website

A responsive static landing page for @sihag_farm.

## Preview locally
Open `index.html` in a browser. Keep the `assets` folder next to it.

## Publish free
1. Create a free account at https://vercel.com/ or https://pages.github.com/.
2. Upload/import this project folder (or push it to a GitHub repository).
3. Deploy as a static site. No build command is required; the output/root directory is the project folder.
4. Your host will provide a public URL.

## Instagram auto-sync
This first version is a polished public-facing site with working profile links and the supplied Instagram QR code. It does **not** scrape Instagram or claim to show live viral rankings. To automatically populate posts and rank by views, connect the Creator account through Meta's official Instagram API, complete OAuth, and store the access token securely in a server-side function. Never put an access token in `index.html` or public JavaScript. The API permissions and insights availability must be confirmed for the account/app before enabling automatic ranking.


Latest update: The uploaded farm profile photo is used in the header/footer, and a Google Maps location section links to the location supplied by the owner.

Reels section update: replaced generic stock-photo cards with Instagram's official embedded Reel previews for the three supplied Reel URLs. Instagram embeds require an internet connection and may be affected by Instagram's embed/privacy availability.

Latest visual update: Reel showcase now uses three locally bundled, generated farm-field and sunset images (no stock animal imagery, no Instagram embed cards). Each scenic card still opens its corresponding supplied Instagram Reel when clicked.
