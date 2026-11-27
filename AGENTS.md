# Prototype Instructions

Run the local server yourself and open the preview in the browser available to this environment. Do not give the user server-start instructions when you can run it.

Before making substantial visual changes, use the Product Design plugin's `get-context` skill when the visual source is unclear or no longer matches the current goal. When the user gives durable prototype-specific design feedback, preferences, or decisions, record them in `AGENTS.md`.

When implementing from a selected generated mock, treat that image as the source of truth for layout, component anatomy, density, spacing, color, typography, visible content, and hierarchy.

Build app UI in `src/`. Keep `.openai/hosting.json`, `worker/index.js`, `scripts/prepare-sites-build.mjs`, and `tests/sites-worker.test.mjs` intact so the same local prototype can be handed to Sites. Before a Sites handoff, run `npm run build` and `npm run test:sites`; the build must leave `dist/client/index.html`, `dist/server/index.js`, and `dist/.openai/hosting.json`.

## RollToCut selected direction

The user selected option 1, **The Unmade Shirt**, from the latest three-image direction set. The visual source is `../RollToCut-object-direction-1-unmade-shirt.png`. Preserve its ivory/forest/sage/powder-blue/orange palette, expressive serif headlines, tactile garment panels, real-roll-width comparison and four connected offer cards. Do not switch to Living Marker or Scenario Folio.

The user prefers original graphical product storytelling, meaningful visuals paired with text, cinematic reveals from multiple directions, Lenis smooth scrolling and GSAP scroll chapters. Keep native scrolling and reduced-motion fallbacks. The four exact module names are Roll Profile, Marker Planning, Fabric Use Comparison and Yield Review. Fabric Use Comparison leads the first paid evaluation.

This is a fictional read-only product concept. Preserve source dates/versions, open gaps, local reviewer action, export labeling and human cutting authority. Do not claim trained AI, real savings, installed integrations, production equipment control, customer traction or submitted intake. The $30,000 annual license is a hypothesis; pilot scope and fee are separate.

The working local preview uses port 5173. Do not publicly deploy or connect a domain without a user request. QA evidence and scope boundaries are in design-qa.md and README.md.

## Refinement feedback / 27 November 2026

The user rejected the first build's visual/motion richness as below HousingRelay and CropEvidence. Their supplied screenshots are quality references for full section environments, independent animated objects, evolving explanatory graphics, large cinematic chapter transitions, and illustrated footer/CTA worlds. Keep The Unmade Shirt metaphor, but make fabric rolls, garment panels, width boundaries, source layers and reviewer handoffs transform independently. Flat background swaps and generic fade-up cards do not satisfy the request. Preserve all product content and functioning fictional review paths.

## Browser refinement / 27 November 2026

User requests more scroll-driven interactions at usable-width comparison, evidence preview, candidate suggestion and AI source workflow. Add an animated source table/cards in chapter 1. Product grid must never become a blank area during reveal; keep cards readable even before animation. Straighten all UI cards and remove card rotations. Redesign footer away from HousingRelay-style pastel column panels. Validate especially the user's 663 × 805 viewport.

Footer follow-up: user explicitly requested undoing the numbered-index footer. Restore the prior fabric panorama, pastel footer columns and closing slogan; keep the other browser-comment refinements.

## Approved identity refinement

User selected logo option 2, Optical Refinement. Production identity uses `public/assets/brand-logo-v2.svg` (outlined horizontal lockup) and `brand-symbol-v2.svg`, plus matching favicon.svg/ICO/PNG/Apple icons. Preserve this approved SVG identity. Added a dedicated Role of AI section describing proposed prediction, constrained search and traceable comparison, with explicit human authority and demo boundaries.
