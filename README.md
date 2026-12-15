# Middleton Island Marine Biological Station — Website

Static HTML website for the [Institute for Seabird Research and Conservation](https://middletonisland.org), supporting the Middleton Island Marine Biological Station in the Gulf of Alaska.

## Pages

| File | Description |
|------|-------------|
| `index.html` | Homepage with stats, team, and research highlights |
| `about.html` | Island history, location, timeline, and FAQ |
| `research.html` | Research areas, news, and scientific timeline |
| `preyscapes.html` | Seabird tracking and diet: 2026 BLKI tracks/diet video, Depot et al. 2026, interactive prey maps |
| `gallery.html` | Photo gallery (People, Island, Research) with lightbox |
| `contact.html` | Contact information and collaboration inquiries |
| `donations.html` | Donations page with Infinite Giving widget |
| `endowment.html` | Endowment case statement and legacy giving information |
| `research-products.html` | Full bibliography (133 publications, 1979–2026), newest first |
| `adopt-a-puffin.html` | Shareable Adopt a Puffin campaign page (own social preview, share buttons) |
| `adopt-a-puffin-widget.html` | Adopt a Puffin donation widget; embedded by iframe, not a standalone page |

## Fundraising campaigns

Each campaign gets two files:

- `<campaign>.html`: the page people share. Social sites (Facebook, LinkedIn, X, Bluesky) build the preview card from this page's `og:` and `twitter:` tags, so a campaign cannot share well as a `#section` of `donations.html`.
- `<campaign>-widget.html`: the Infinite Giving widget for that campaign's appId. Every IG widget uses the same `#ig-widget` id and a global `igSettings`, so each must sit in its own file and load by iframe.

To add one: copy `adopt-a-puffin.html` and follow the checklist comment at its top, copy `adopt-a-puffin-widget.html` with the new appId, add a card to `donations.html` with a "Share this campaign" link, and add the page to `sitemap.xml`.

After the page is live, paste its URL into Facebook's Sharing Debugger and LinkedIn's Post Inspector to check the preview card. Facebook caches previews: use "Scrape Again" there after editing the tags.

## Design

- Ocean-themed color palette with CSS custom properties
- Google Fonts: Cormorant Garamond (serif) and Outfit (sans-serif)
- Responsive layout for desktop, tablet, and mobile
- Self-contained — all CSS and JavaScript embedded per page, no build step required

## Media

Local images are stored in `media/`.

## Deployment

These are static HTML files with no server-side requirements. Upload the directory to any static host (GitHub Pages, Netlify, Cloudflare Pages, etc.).
