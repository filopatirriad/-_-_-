# Wedding Invitation – Mohamed & Rana
Files: index.html (the whole site) + og.jpg (WhatsApp preview image).

## Before publishing
1. In index.html change `<meta property="og:image" content="/og.jpg">` to the full link, e.g. `https://YOUR-SITE.netlify.app/og.jpg`
   (WhatsApp needs an absolute URL). Also add `<meta property="og:url" content="https://YOUR-SITE.netlify.app/">`.
2. Edit the `CFG` object near the end of index.html: mapsUrl, rsvpEndpoint, whatsappNumber.

## GitHub
Create a repo, upload these files to the root, commit.

## Deploy (free)
- Netlify: Add new site > Import from GitHub > pick the repo > Deploy (no build command, publish dir `/`).
- or Vercel: Add New > Project > import the repo > Deploy.
