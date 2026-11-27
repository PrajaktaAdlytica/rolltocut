# RollToCut design QA

Source visual truth: `../RollToCut-object-direction-1-unmade-shirt.png` (793 × 1983 px).
Implementation: http://localhost:5173/ (1440 × 1000 CSS px, DPR 1); mobile 390 × 844 CSS px, DPR 1.
State: homepage, settled initial reveal; synthetic workbench pending/approved/open; local intake draft.

## Comparison history

Iteration 1:
- P1: initial hero lacked the reference’s tactile lower fabric scene. Added original atelier/stage asset as an independent layer. Evidence: qa/home-desktop-v1.png → qa/home-desktop-v2.png.
- P1: v2 shirt image has a visible rectangular studio background over the stage. Resolved with a true alpha garment asset; the rectangular background is gone in qa/home-desktop-final.png. Evidence: qa/comparison-hero-v2.png, combined source and browser capture.
- P2: mobile case table forced the grid beyond 390 px. Added min-width:0 to grid children and internal table overflow. Revised browser measurement: document width equals viewport width (390 px). Evidence: qa/case-mobile.png.
- P2: baseline label sat over the candidate strip. Moved overlay from 75% to 67%; candidate to 87%.
- P2: GSAP attempted homepage-only selectors on supporting routes. Guarded target creation by DOM presence.
- P2: desktop pin could remain after a responsive breakpoint change. Motion lifecycle now rebuilds when the desktop breakpoint changes.

## Fidelity surfaces checked
- Fonts: local Newsreader regular/italic display and Manrope UI. Same expressive serif hierarchy and restrained sans-serif evidence treatment as the target. Widescreen wrapping intentionally differs from the 793 px concept sheet.
- Spacing: complete responsive website extends beyond the three-section concept. Hero, comparison and suite retain the selected order. Dense workbench is a separate product screen.
- Colors: ivory, dark forest, sage, powder blue, restrained orange; accessible semantic status text.
- Images: original independently generated garment, comparison, roll, folio and atelier assets. The alpha garment sits cleanly over the atelier stage.
- Copy: corrected mock’s dimensionally incorrect planned-yield label. All widths are cm; nominal consumption is m; actual consumption remains missing. No savings claim.

## Browser interactions verified
- Roll A/B selection updates width checks.
- Reviewer note + approve example creates a local decision.
- Export downloads a JSON record with the current decision.
- Source buttons show source ID, date/version and fictional detail.
- RTC-002 disables approval and accepts a Leave open action.
- Pilot form validates required fields, prepares a local draft, and clearly reports no submission.
- Mobile navigation and product menu reach Roll Profile.

## Final comparison and iteration evidence

Iteration 2 fixed the hero rectangle with an Image Gen transparent edit and retained the original fabric weave. `qa/comparison-hero-final.png` places the selected 793 × 768 hero crop and final 1440 × 1000 browser capture in the same comparison image. Each is scaled proportionally for inspection; no stretching or exact pixel-match claim. This is a deliberate widescreen adaptation of a tall concept sheet: normal-size live UI, more horizontal breathing room, and a shorter first viewport.

Focused evidence: `qa/comparison-evidence-final.png` combines the source card region, final live desktop cards and a real mobile evidence view. Source ID, source date/version, simulation label, decision and reason remain readable. The source's decorative thread connectors have been simplified; the meaningful source relationships appear explicitly in the workbench.

Suite comparison: `qa/comparison-suite-final.png` combines the selected module cards and final browser cards. Original roll, garment patterns and folio artwork is retained. Live labels show measured width, candidate review and planned/actual states. The mock's incorrect “planned 142 cm” was intentionally replaced with nominal planned total 34 m / actual pending.

The horizontal planner chapter initially let a moving card show above/below its heading. Added a dedicated overflow viewport and calculated travel from the viewport's actual width. `qa/reviewer-horizontal-final.png` shows the clipped moving sequence with the heading unobstructed. Partial cards during travel are expected; the three cards enter sequentially. Mobile uses a normal vertical stack.

## Final verification

- Browser-rendered homepage and module pages inspected; all four distinct module routes reached through real links.
- 1440 × 1000, 1024 × 900 and 390 × 844 CSS px tested. Document width equals viewport width. The mobile table is 520 px internally within a 299 px scroll region.
- Current-decision export downloaded through the browser and its JSON checked: approved_example, DEMO · SIMULATED DATA, current 142 cm roll selection, equipment_control:false. Saved as RollToCut-browser-example-export.json.
- Same approved decision captured in qa/case-desktop.png (1440 × 2574 px) and qa/case-mobile.png (390 × 4220 px full record). These are full-page browser captures; use the focused evidence view for 1:1 text inspection.
- Prior order version correctly withholds a comparison and disables approval. Incomplete case approval also remains disabled.
- Source controls, local decisions, reset, export, mobile navigation and pilot draft flow exercised. Keyboard Tab from the scrollable table reaches the source controls.
- Console errors and warnings checked after final reload and route transitions: none.
- Production build passes. Four static-worker packaging tests pass.
- Focus styles, labels and reduced-motion fallback inspected in code. Reduced-motion OS emulation, screen-reader testing and a formal accessibility audit were not performed.

## Final fidelity assessment

- Typography: expressive Newsreader display/italic and Manrope UI preserve the selected hierarchy. No missing font assets observed.
- Layout: garment-led hero, blue comparison chapter, four connected offers and evidence ribbon preserved. Additional required pages extend the selected direction.
- Colors: forest/ivory/sage/blue/orange remain consistent across homepage, module pages, workbench and forms.
- Images: separate original assets; no screenshot-as-page, drawn placeholder illustrations or custom SVG substitutions. Transparent garment removes visible compositing seams.
- Copy: exact module names, human decision authority, proposed pricing, fictional records, unresolved gaps and commercial limits preserved.

No actionable P0/P1/P2 issues remain. P3: a future refinement can animate independent garment panels rather than the composite garment layer, and further tailor supporting-page hero illustrations. Neither is necessary for the working concept.

## Implementation checklist

- [x] Source and implementation compared together, full composition and focused regions.
- [x] Hero compositing, mobile overflow, label placement and horizontal clipping fixed and recaptured.
- [x] Primary fictional review and intake paths verified.
- [x] Complete product/supporting routes, logo and favicon included.
- [x] Build and required packaging checks passed.
- [x] Local preview retained; no public deployment or backend claimed.

final result: passed
