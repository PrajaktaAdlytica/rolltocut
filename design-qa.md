# RollToCut: annotated refinement QA

final result: passed

## Source and state

User browser comments 1–7 and their screenshots are the visual source for this refinement. The selected Unmade Shirt direction remains the brand source (`../RollToCut-object-direction-1-unmade-shirt.png`). Requests: more scroll interaction at width comparison, evidence, suggestion and AI workflow; restore blank module grid; add source table; distinct footer; straighten all UI cards.

Live implementation: http://localhost:5173/. Browser-rendered evidence: `qa-v3/`. Tested user viewport 663 × 805 CSS px, phone 390 × 844 and desktop 1440 × 1000. Screenshot dimensions equal CSS dimensions (1×). Full-page source crops preserve the same 1× scale. Supplied browser annotations have approximately 1.59× image density; they were interpreted as UI quality/behavior evidence, not compared as raw 1× pixels.

Full-view comparison: `qa-v3/footer-comparison.jpg` combines the actual prior desktop footer (`qa-v2/footer-controls-final.png`) and revised footer at the same 1440 × 1000 viewport. Both were opened together. New numbered product rows and asymmetric evaluation invitation replace the previous colored columns and large footer slogan. The last redundant background label was removed after the first comparison and the final desktop screenshot recaptured; DOM verified its absence.

Focused evidence opened: `source-table-663.png`, `evidence-663.png`, `source-phone-final.png`; all are crops of real browser full-page captures. Phone table acceptance uses the final crop, not the earlier clipped version. `products-663.png` plus DOM inspection verifies four visible offers. `intelligence-663.png` records scroll-selected constrained-comparison state. `source-desktop-final.png` shows the complete new source register.

## Findings, changes and post-fix evidence

- [P1, resolved] Product cards could remain invisible. Generic reveal first cached opacity 0; a second card-specific reveal then treated that as its final opacity. Removed duplicate ownership, made general content reveals translate without hiding text, and enforced visible module surfaces. At 663 px all four cards have opacity 1 and height 526/527 px; actual artwork, text and links are visible. No empty placeholder area remains.
- [P2, resolved] Tilted source, review, constraint, AI and evaluation surfaces. Removed their CSS rotations and AI stack rotation tween. Browser matrix inspection confirms UI cards have identity rotation with translation only. Existing raster objects retain their natural perspective; card surfaces stay straight throughout motion.
- [P2, resolved] Marked sections lacked meaningful scroll responses. Width artwork now moves through a measured-ruler/check/review sequence, with independently moving baseline and candidate outcomes. Evidence roll panels move separately and three width bars draw to scale. Suggestion contents progress with the viewport and the unresolved-gap border strengthens. Source table rows enter sequentially. AI diagram movement advances the four-step explanation and its callout. Browser observed AI active state change 0 → 2 and stack transform from scale .94/y55 to scale .991/y4.01 during scroll.
- [P2, resolved] First chapter had only one floating source card. Replaced it with a real three-row register: approved FT-12 pattern family v3, revised 120-garment order v2, Roll B measured usable width v1. Table and rows are scroll-linked without hiding content.
- [P2, resolved] New phone register inherited a global min-width of 520 px, clipping Version. Scoped min-width 0, fixed table layout and column proportions; raised phone row text to 10 px. At 390 px the table is 305 px inside a 343 px card; right edge of the final column is 347.6 px, inside the card and viewport. `source-phone-final.png` visibly includes every version.
- [P2, resolved] Footer resembled the reference site's pastel link panels. Replaced it with a textile-backed evaluation invitation and four numbered, ruled product links. Supporting links sit in one compact index. Desktop/663/390 checks show no horizontal overflow.

## Required fidelity checks

- Fonts: existing local Newsreader and Manrope preserved. Serif section/product hierarchy remains consistent. Source table uses compact but readable UI typography; all three phone columns fit.
- Spacing: product cards maintain a real grid and readable source ribbon; table occupies the first chapter's visual area without overlapping copy. Footer changes from two columns to stacked invitation/index on smaller screens. Final footer reserves motion-control clearance.
- Colors: ivory, forest, sage, blue and blush remain within the selected brand. Width conflict has a red label and bar; candidate remains explicitly for review. Footer uses one neutral material surface rather than pastel panels.
- Images: original textile/garment/room assets retained at correct aspect ratios; no replacement placeholder artwork. UI cards are straight; illustrated objects retain intentional material perspective.
- Copy: factual demo values remain 150 labeled / 147 or 142 usable; M146 exceeds Roll B, M141 is only a candidate. Actual consumption, yield and savings remain unvalidated. Table source versions match existing fictional records. No automatic approval or equipment control added.
- Controls: roll selectors, chapter links, AI expansion buttons, footer product routes and top link remain semantic. Pause motion leaves all text, bars, source rows and product cards readable. Reduced-motion branch remains in place.

## Verification

- Browser checked user viewport, phone and desktop; no page overflow in checked states.
- Scroll progression observed; active source-workflow state and independent artwork transforms verified.
- Straight card matrices inspected, including review gate, constraint tags, source ribbon, AI notes and evaluation card.
- Phone still mode captured with all content; final phone table verified after its layout fix.
- Console: no errors or warnings returned in the checked session.
- `npm run build`: passed. `npm run test:sites`: 4 passed, 0 failed.
- Preview left open, motion enabled, temporary viewport reset.

No actionable P0/P1/P2 findings remain in the checked states. Prior full functional workflow checks remain in `qa/design-qa-v1.md`; previous visual pass is archived in `qa-v2/design-qa-v2.md`. This refinement did not resubmit intake or create new case decisions. Cross-browser and formal assistive-technology testing remain outside this local pass.

## Approved option 2 / SVG branding and AI section

final result: passed

Source: `../RollToCut-logo-refinement-options.png`, selected second row. Combined source/SVG comparison opened in `qa-brand/logo-comparison.png`. Final symbol, outlined wordmark and horizontal/stacked lockups are original editable SVG paths, in forest, white and black. Wordmark uses outlined Newsreader Medium with OFL license included. Rebalanced symbol/wordmark proportions after the first comparison to better retain the selected silhouette. Final raster preview is `../rolltocut-brand-kit/logo-preview.png` and final browser evidence `qa-brand/final-preview.png`. Header uses the shared SVG lockup across routes and footer. SVG, ICO, PNG and Apple favicon references verified in document head; 13 SVGs parsed successfully.

New AI section rendered in `qa-brand/desktop-ai.png` at 1440 px wide and `qa-brand/phone-ai.png` at 390 px. Three straight cards explain proposed width prediction, constrained layout search and traceable comparison. Human authority and synthetic-demo/no-trained-model boundaries are explicit. Desktop cards use an aligned three-column grid; phone stacks them. Fonts remain Newsreader/Manrope, brand colors remain forest/ivory with sage/blue/blush accents, copy is fully readable, SVG imagery is crisp, and section spacing follows existing layout rhythm. No horizontal overflow in checked desktop/phone/default viewports. Browser confirmed all three AI cards and successfully loaded final logo (165 × 39.16 px at default viewport). Browser annotation overlay in one phone header capture is user tooling, not site markup. No new P0/P1/P2 findings. Existing footer was preserved as explicitly requested. Build passed; four hosting tests passed.
