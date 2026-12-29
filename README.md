# Why You Really Lose — whyyoulose.com (v3, live 30 Dec 2026)

Single self-contained `index.html` plus `og.png`, `robots.txt`, `sitemap.xml`, `CNAME`.
No build step, no backend, no API key. The browser fetches the player's last two
monthly archives from the public Chess.com API
(`api.chess.com/pub/player/{username}/games/archives`), computes everything
client-side, and renders the report. Final-position material is read from each
game's `fen` field, so no chess library is needed.

## Positioning (v3, flipped gate)

"You don't just lose at chess. You lose at certain times, in certain moods,
against certain players." Competitor King Takes King gives its full report free,
so v3 gives away **all five leak dimensions free** — Tilt and Matchups first
(signature: session psychology nobody else scores), then Clock, Conversion,
Openings — each with sample size, evidence games ("the receipts"), and a
"do this next" prescription. No blur, no cosmetic paywall.

Pro (planned US$5/month, **not charging**) is the tracking product: 12-month
history, weekly leak delta, spike alerts, verified-fix tracking. The CTA is a
mailto waitlist (mingtaoqi@muse.ai) with a GoatCounter `pro-interest` event.
No payments until the Chess.com permission question is settled in writing.

## Features

- Empty username box (no prefilled default); `?u=<username>` auto-runs (share links)
- Input normalisation: `@user`, pasted `chess.com/member/…` URLs; spaces rejected clearly
- Time-class selector (All/Bullet/Blitz/Rapid) re-scores from fetched games
- Tilt: after-loss vs after-win, sitting fade, hour bands (viewer's timezone),
  longest loss streak. Matchups: vs higher/similar/lower rated with expected score
- Share: copy summary + canvas PNG card (download / Web Share where available)
- 15s fetch timeout, distinct 429 message, retry button
- GoatCounter (whyyoulose.goatcounter.com): pageview, `analyse/<username>`,
  `analyse/manual|shared`, `search-submit`, `search-error-<type>`, `share-copy`,
  `share-image`, `pro-interest`, `youtube-click`. Searched usernames are logged
  for stats and the page says so (not "anonymously").

## Run it

- `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`

## Deploy

GitHub Pages: repo `mingtaoqi-personal/whyyoulose`, main branch root, custom
domain whyyoulose.com (CNAME file), HTTPS enforced. Push via the GitHub
connector `push-files` (UTF-8 files); `og.png` is binary and goes via
`create_or_update_file` with base64 content. See DEPLOY.md.

## Watch-outs

- Not affiliated with Chess.com — keep the disclaimer, no logo/trademark use.
  PubAPI guidance allows commercial use if no abuse/copying; the legal FAQ says
  competing/AI automated access needs written permission. Get written OK before charging.
- Leak scores are unbenchmarked heuristics; sample sizes are shown per dimension.
