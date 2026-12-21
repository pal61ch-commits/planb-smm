# Plan B full-site QA plan

## 1. Static preflight

1. Verify the route counts and that there are no duplicate entries.
2. Resolve every active route to its source file.
3. Compare every immutable file with the baseline worktree using SHA-256.
4. Preserve title, description, canonical, and JSON-LD values from the baseline for pre-existing routes. Validate complete metadata and structured data for each new content route.
5. Check the exact shared-asset contract:
   - homepage: Scrollcraft plus `home-depth` assets;
   - other marketing routes: Scrollcraft plus `site-depth` assets;
   - current legal routes: `legal-depth.css` only.
6. Resolve all internal links and fragments, including extensionless routes.
7. Verify the sitemap contains the expected 53-URL set.
8. Verify the video library has exactly two playable video elements, captions, posters, VideoObject markup, no autoplay, and all six local media assets.

## 2. Local route server

Run `server.mjs`, which mirrors the GitHub Pages resolution used by the live site:

- `/` resolves to `index.html`;
- `/x` resolves to `x.html`;
- `/x/` resolves to `x/index.html`;
- an unknown path returns 404.

This is required because Python's basic HTTP server does not resolve the site's extensionless URLs.

## 3. Full-route render sweep

Render all 64 active routes at:

- 1440 × 900;
- 390 × 844.

Check HTTP and resource status, console exceptions, horizontal overflow, metadata, JSON-LD, broken images, duplicate IDs, labels, control names, blank-target rel attributes, landmarks, asset counts, Scrollcraft instance count, and reveal completion.

## 4. Representative responsive sweep

Render ten representatives covering every page family, including the video library and a new article, at:

- 1280 × 720;
- 768 × 1024;
- 360 × 640;
- 320 × 568.

The desktop/mobile representative runs also produce viewport screenshots and execute a keyboard-focus sweep.

## 5. Reduced motion and no-JS

At 390 × 844, representative pages must satisfy:

- reduced-motion media query is active;
- Scrollcraft uses reduced mode;
- no infinite animation remains active;
- smooth scrolling is disabled;
- no reveal content remains hidden;
- with JavaScript disabled, content, navigation, direct contacts, and forms remain visible.

## 6. Consent and form behavior

Test fresh, denied, granted, revoked, expired/tampered analytics choices. No request to Yandex analytics may occur before consent.

For all three lead forms, test validation, focus/error status, exact POST body, attribution fields, success/reset, analytics goal, failure fallback, and button recovery. Both success and failure responses are generated inside Playwright.

## 7. Redirects and evidence

Verify all four legacy redirects preserve query string and fragment. Write a machine-readable report and representative screenshots to `scrollcraft/lab/planb-site/`.

## Run

```bash
cd /Users/konstantin/content-factory/planb-landing-scrollcraft-home/scrollcraft/builds/planb-site
npm install
npm run qa
```

Optional overrides:

```bash
PLANB_SITE_ROOT=/path/to/candidate \
PLANB_BASELINE_ROOT=/path/to/baseline \
SCROLLCRAFT_CHROME=/path/to/chrome \
npm run qa
```

Weekly website batch 2026-10-12: 4 new articles, 2 revisions; 32 canonical blog articles; 56 marketing / 61 active / 59 sitemap URLs. QA fixture lead route and current PD document hashes follow published Mac cutover fef7c180; analytics-consent archived snapshot remains independently pinned.

Weekly website batch 2026-10-19: 3 new articles, 3 revisions; 35 canonical blog articles; 59 marketing / 64 active / 62 sitemap URLs. Two already published Telegram videos are copied unchanged with local posters under the owner18Oct website-video instruction.

Weekly website batch 2026-10-27: 3 new articles, 1 revisions; 38 canonical blog articles; 62 marketing / 67 active / 65 sitemap URLs. One already published Telegram video is copied unchanged with a local poster under the owner18Oct website-video instruction.

Weekly website batch 2026-11-02: 2 new articles, 0 revisions; 40 canonical blog articles; 64 marketing / 69 active / 67 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-09: 1 new articles, 2 revisions; 41 canonical blog articles; 65 marketing / 70 active / 68 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-16: 3 new articles, 2 revisions; 44 canonical blog articles; 68 marketing / 73 active / 71 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-23: 1 new articles, 7 revisions; 45 canonical blog articles; 69 marketing / 74 active / 72 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-30: 1 new articles, 1 revisions; 46 canonical blog articles; 70 marketing / 75 active / 73 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-07: 4 new articles, 0 revisions; 50 canonical blog articles; 74 marketing / 79 active / 77 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-14: 5 new articles, 2 revisions; 55 canonical blog articles; 79 marketing / 84 active / 82 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-21: 1 new articles, 1 revisions; 56 canonical blog articles; 80 marketing / 85 active / 83 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.
