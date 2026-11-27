# RollToCut — The Unmade Shirt

Working frontend concept based on the selected visual direction. React 19 / Vite 6 / React Router / GSAP ScrollTrigger / Lenis. Local Newsreader and Manrope fonts. Original generated artwork and fabric-roll identity; Phosphor UI icons.

Run `npm install` then `npm run dev -- --host 0.0.0.0 --port 5173`.
Build with `npm run build`. Validate the static hosting worker with `npm run test:sites`.

## What works

- Homepage: garment reveal, fabric-width chapter, four module offers, evidence preview, desktop horizontal reviewer story, AI explanation, pilot prerequisites and FAQ.
- Separate pages for Roll Profile, Marker Planning, Fabric Use Comparison and Yield Review; platform, use cases, methodology, proposed pricing, integrations, company, trust, contact, sources and legal/access pages.
- Public fictional walkthrough, case queue, separate simulated buyer account, two case workbenches.
- RTC-001: roll selection and order-version selection, width checks, source inspection, local reviewer decision/history and current-state JSON export.
- RTC-002: missing evidence; approval unavailable, open/rejected example decisions and export.
- Pilot/contact form validates fields, requires an explicit follow-up choice and produces a downloadable local draft. No backend submission.
- Sign-in is a polished unconnected preview with clear feedback. No account is accessed.

## Boundaries

All case records, organizations, source IDs, dates and activities are fictional. The layout artwork is illustrative, not a computed nest. The preview uses precalculated synthetic fixtures, width checks and nominal length arithmetic; no trained model or certified manufacturing feasibility. Actual consumption remains unavailable. It controls no equipment and creates no production instruction.

Local decisions use localStorage under RTC-001/RTC-002. Reset within each case clears its decision. Coarse event names and timestamps use sessionStorage under rtc-events; no personal or case fields are tracked. Form contents stay in memory unless the user downloads their own draft.

The $30,000 annual factory-license figure remains a hypothesis. Pilot fee, permissions, baseline, success criteria and signed scope must be agreed separately. A real pilot requires a budget owner, authorized representative records and a named reviewer accepting the protocol.

## Deliverables

- `qa/`: real desktop/mobile browser captures and combined reference comparisons.
- `design-qa.md`: visual comparison, fixes, verification and limitations.
- `RollToCut-browser-example-export.json`: export created through the working browser UI.
- `public/records/`: original synthetic fixtures.
- `design-assets/`: original generated PNG masters; optimized WebP assets served from public/assets.

No public deployment, custom-domain connection, production authentication, form endpoint, real analytics or factory integration has been configured.

## Visual refinement / 27 November 2026

The second build expands The Unmade Shirt into a continuous cutting-room environment. Original full-bleed cream, powder-blue and blush room/table imagery supports four independently animated garment layers, a working usable-width ruler, three navigable desktop scroll chapters, an expandable source-layer explanation, a miniature evaluation scene and a fabric-roll panorama footer. Mobile uses vertical chapters. Pause motion and operating-system reduced motion remove pinning and leave every chapter readable.

`qa-v2/` contains desktop (1440 × 1000), tablet (1024 × 768), mobile (390 × 844), still-state and combined visual-reference evidence. HousingRelay and CropEvidence supplied quality references for environmental imagery and narrative transitions; their branding and artwork were not reused.

## Browser comment refinement

Removed card tilts, fixed duplicate module reveal ownership, added scroll-linked width/evidence bars and staged suggestion contents, replaced chapter 1 source card with a three-row animated register, and made the AI source sequence respond to diagram scrolling. The footer now uses an asymmetric evaluation invitation and numbered product index. Checks at 663 × 805, 390 × 844 and 1440 × 1000 are saved in `qa-v3/`.

## Approved logo and Role of AI

Option 2 is now an outlined SVG identity: `public/assets/brand-logo-v2.svg` and `brand-symbol-v2.svg`. Master set and favicon derivatives are delivered separately in `../rolltocut-brand-kit/` and `../RollToCut-brand-kit.zip`. The new `RoleOfAI` homepage section explains proposed predictive width estimation, constrained search and traceable comparison, with human approval and demo limitations.

## GitHub and Vercel handoff

Application source is at repository root. See `DEPLOYMENT.md` for Vercel import steps and `QA-NAVIGATION.md` for the final navigation audit. `brand-kit/` contains the approved SVG/favicons; `deliverables/` preserves the research, direction boards and brand archive. Generated builds, dependencies and secrets are excluded from Git. Only `dist/client` is served by Vercel.
