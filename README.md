# winterscopex.com

The home page of winterscopex.com: two cards that open the two project sites.

| Link | Goes to | Built by |
|---|---|---|
| winterscopex.com/sponsorships | winterscopex.com/sponsor-tracker/ | [sponsor-tracker](https://github.com/coltenmorris/sponsor-tracker) (brand deals, synced from Gmail twice a day) |
| winterscopex.com/analytics | winterscopex.com/winter-ig/ | [winter-ig](https://github.com/coltenmorris/winter-ig) (Instagram media kit and analytics) |

How it works: this repo is the GitHub Pages *user site* (`coltenmorris.github.io`) with the custom domain in `CNAME`. GitHub serves every other repo that has Pages turned on (and no custom domain of its own) under that same domain at `/<repo-name>/`, so both trackers keep updating from their own repos with nothing to copy between them.

The Analytics card also has a **Live followers** button that opens the live follower ticker in the Streamlit app (https://winter-media.streamlit.app/creator), which keeps the Instagram token on its server.

Files: `index.html` (the page), `fonts/` (Schibsted Grotesk, SIL Open Font License; the page matches the winter-ig analytics design), and `sponsorships/` and `analytics/` (short redirects).
