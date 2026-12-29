# Deploy whyyoulose.com

Live since 25 Dec 2026; v3 deployed 30 Dec 2026.

- Host: GitHub Pages, repo `mingtaoqi-personal/whyyoulose` (public),
  main branch, root folder, custom domain whyyoulose.com, Enforce HTTPS on.
- DNS at GoDaddy points the apex at GitHub Pages; `CNAME` file in the repo
  contains `whyyoulose.com`. Do not delete it.
- Files: `index.html`, `CNAME`, `og.png`, `robots.txt`, `sitemap.xml`
  (README.md in repo is empty/generated; the workspace README is the real doc).

## Pushing an update

1. Verify locally first (JS syntax, headless analysis tests against the live
   Chess.com API, local HTTP 200).
2. Check remote head (`list_commits`) and that local files match the expected
   sync base (record: `~/workspace/chess-analyser.muse-github-snapshot-sync.json`).
3. UTF-8 files: GitHub connector `push-files` with a NUL-delimited manifest
   outside the source dir. Binary files (og.png) cannot go through push-files;
   use `create_or_update_file` with base64 content via `call-tool`.
4. Record the confirmed commit SHA in the sync record.
5. Fetch https://whyyoulose.com and confirm the new markers are live
   (Pages can take a minute or two).
