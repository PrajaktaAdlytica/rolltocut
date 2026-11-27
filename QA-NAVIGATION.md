# Final navigation QA / 27 November 2026

Result: passed after fixes.

- Browser crawled all 25 linked application routes. Each rendered its expected heading; no missing local anchor targets, loaded-image errors or horizontal overflow were found in this route pass. Raw route/link inventory: `qa-navigation/route-crawl.json`.
- Clicked all four desktop product dropdown destinations and verified automatic menu closure after navigation. Tested mobile product dropdown, pilot CTA and sign-in link at 390 × 844.
- Fixed Escape dismissal with focus return, outside-header dismissal and same-page menu closure. Retested desktop Escape and mobile Escape successfully.
- Fixed direct section URL entry. React development Strict Mode previously cleared the first pending anchor navigation; a pending-hash ref now survives effect setup/cleanup. Retest `/#role-of-ai` landed 94.93 px below the page top with scrollY 8649, beneath the sticky header. Evidence: `qa-navigation/fixed-anchor.json` and screenshot.
- Homepage logo now returns to top even when already on the homepage; browser verified scrollY 0.
- Walkthrough → RTC-001 → case queue → RTC-002 works. Source evidence controls work. Unsupported prior order mix disables candidate approval; incomplete RTC-002 also disallows approval.
- Pilot form accepted explicitly fictional QA values, prepared a local draft and downloaded JSON. Case JSON export downloaded successfully. No real submission was sent.
- Sign-in form shows its explicit unconnected-preview feedback; Need access navigates to `/access-help`.
- Missing route renders the designed 404 screen and its home recovery link works.
- External Lectra reference returned 404 at its old product URL. Replaced it with the verified current official library URL.
- No browser console warnings/errors in final clean QA session.
- Build and all four Sites worker tests passed. Vercel output directory and SPA rewrites are configured.

This is a local frontend QA pass. Vercel deployment and post-deployment verification still need to happen after import; authentication, real form submission and real AI processing are intentionally not connected. The user's annotated tab intercepted pointer interactions, so interaction regression checks used a separate clean tab in the same in-app browser. No device-emulation change was left active.
