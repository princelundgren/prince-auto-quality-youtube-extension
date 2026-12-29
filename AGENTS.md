# Prince Auto Quality for YouTube — agent notes

Everything in this repository is public: write nothing personal into it.

- Test: `node --test` (no dependencies, no build step)
- The fix depends on timing: `src/content.js` must run at `document_start` and write
  `yt-player-quality` before YouTube's player starts. Never set quality through the player's
  methods after load; that switch is what restarts the video
- `src/quality.js` is a classic script shared by the content script, the popup and the tests, so
  it can't use `import`/`export`
- The shape of `yt-player-quality` is YouTube's, not ours: change it only after reading the value
  YouTube writes when quality is picked by hand

## Design goals

The goals and their reasons are in `README.md`, "Design goals". What they mean for a change:

- No background service worker, timers (`setInterval`, `setTimeout`, `requestAnimationFrame`),
  `MutationObserver`, polling or network calls in `src/`; `test/design-goals.test.js` enforces
  this and the permissions below
- Permissions stay `storage` alone, on `https://www.youtube.com/*` alone, top frame only: YouTube
  Music and videos embedded in other websites are left alone by the maintainer's decision, so no
  `music.youtube.com`, `all_frames` or `youtube-nocookie.com`
- No dependencies, bundler or framework; the popup stays one plain HTML control
- A feature that needs any of the above, or adds a second job besides the starting quality, is
  proposed in an issue first, not built

## Releasing

- The store package is `git archive` of a tag: `.gitattributes` export-ignore keeps everything but
  the files the browser loads and `LICENSE` out, and `test/package.test.js` pins that list. No
  minifier or bundler: Chrome Web Store review asks for code as authored
- Bump `version` in `manifest.json` through a PR, then tag the merge commit `v<version>` and push
  the tag; `.github/workflows/release.yml` tests, checks the tag is on `main` and matches the
  manifest, and attaches the zip to a GitHub release, which is uploaded in the store's Developer
  Dashboard
- Store listing text: `store/listing.md`. Icons, store images and the website cards are rendered from
  `icons/icon.svg` and `store/*.html`: `npm install --no-save playwright && npx playwright install
  chromium && node scripts/render-images.mjs`, then commit the PNGs
