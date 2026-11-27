# RollToCut visual refinement QA

final result: passed

## Scope and visual truth

Selected direction: `../RollToCut-object-direction-1-unmade-shirt.png` (793 × 1983 px). Latest user feedback supersedes its plain background treatment: build fuller environments and meaningful object motion using the supplied HousingRelay / CropEvidence screenshots as quality references. This is an original RollToCut interpretation, not a pixel clone of either company.

Quality reference opened and compared: `/Users/prajaktagaikwad/Desktop/Screenshot 2026-11-27 at 11.30.59.png` (2880 × 1800 px), reviewer-control scene. Full reference set was supplied inline. Brand, garment metaphor, palette and four exact modules remain from the selected direction.

Implementation: `http://localhost:5173/`. Final screenshots in `qa-v2/` are browser-rendered. Desktop 1440 × 1000 CSS px / screenshot 1440 × 1000 px; tablet 1024 × 768; mobile 390 × 844. Screenshots are 1 pixel per CSS pixel. Original mock is a tall compositional board, not a matching browser viewport; comparisons therefore judge hierarchy, material art, palette and narrative, not spurious pixel equality. CropEvidence source chrome was removed and the 2× source region downsampled for comparison. No viewport/device-frame mismatch was filed as a finding.

## Comparison evidence

- `qa-v2/selected-direction-vs-v2-hero.jpg`: selected source and final opening scene combined in the same image, opened and reviewed.
- `qa-v2/reference-vs-v2-story.jpg`: CropEvidence quality reference and RollToCut reviewer chapter together, opened and reviewed. Both use a substantial illustrated environment and human decision boundary; product imagery and copy intentionally differ.
- `qa-v2/focused-postfix.jpg`: legible comparison outcomes and separated evaluation actions, opened and reviewed at detail scale.
- `qa-v2/hero-desktop-final.png`, `width-desktop-final.png`, `story-source-desktop.png`, `story-constraints-desktop.png`, `story-review-desktop.png`, `intelligence-desktop.png`.
- `qa-v2/evaluation-postfix.png` and `footer-controls-final.png`: evaluation composition and final footer clearance. Full-page still capture is supplementary; sticky header positioning in full-page capture is a capture artifact, so footer acceptance uses the viewport capture.
- `qa-v2/hero-mobile.png`, `width-results-mobile.png`, `story-constraints-mobile.png`, `workbench-mobile.png`, `hero-tablet.png`.

## Findings and iteration history

1. [P1, resolved] Previous build lacked the environmental richness and narrative motion in the user references. Replaced flat sections with original cutting-room / blue-table / blush-room environments, independently moving collar/body/sleeves, navigable horizontal chapters, source-layer illustration and a fabric panorama. Post-fix hero and story comparisons show a coherent visual world while retaining The Unmade Shirt.
2. [P2, resolved] Width result reveal completed too late, leaving the candidate faint while the section was visible. Shortened its scroll range. Final browser inspection reports opacity 1 for both results; `width-desktop-final.png` confirms both legible.
3. [P2, resolved] Evaluation secondary action crowded its primary button. Made it a separate flex row with 20 px top spacing. `evaluation-postfix.png` and focused comparison confirm separation.
4. [P2, resolved] Mobile explanations were too small. Increased primary section body copy to 14 px and expanded supporting text sizes. Mobile width and chapter screenshots show readable copy without horizontal overflow.
5. [P2, resolved] Intro and scroll timelines shared transform properties on garment images. Added independent intro wrappers so scroll transforms belong to the actual four registered layers. Final hero captures confirm aligned parts; individual layer transforms were inspected during scrolling.
6. [P2, resolved] Lenis anchor offset duplicated CSS header clearance. Removed extra offset. Final DOM measurement places width section at 95 px under the 88 px header.
7. [P2, resolved] Persistent motion control could overlap the footer Back to top link. Reserved 90 px footer bottom space and added explicit top navigation. `footer-controls-final.png` shows clearance; browser verified top scrollY 0 in both still mode and motion mode, with motion state unchanged.

No actionable P0/P1/P2 findings remain in the checked states.

## Required fidelity surfaces

- Typography: local Newsreader display serif and Manrope UI sans confirmed from computed styles. Editorial hierarchy and italic endings retain the chosen direction. No clipped display text in checked desktop/mobile states. Fine source metadata remains deliberately subordinate.
- Spacing/layout: full scene compositions, aligned left copy, ample environmental art, distinct four-module cards and clear action spacing. Desktop and tablet maintain horizontal narrative; mobile stacks every chapter. Browser measured no horizontal page overflow at 1440, 1024 or 390 px.
- Color/tokens: ivory, forest, sage, powder blue, blush and restrained orange remain coherent with the source. Active roll and unresolved width states have distinct color and written labels. Dark source section uses ivory text.
- Imagery: original raster assets, sharp WebP delivery, true-alpha registered garment parts, no placeholder illustrations or CSS replacements. Cropping of decorative parts during the separation animation is intentional; controls and explanation stay readable. Cream, blue and blush environments are original to this build.
- Copy/content: exact module names and fictional demo labeling retained. 142/147 cm usable widths, 150 cm labels, revised 120-garment mix, source dates/version and open actual-consumption gap remain explicit. FT-12 is the fictional pattern family associated with DEMO-PAT-41, not a second source ID. No trained model, achieved savings or automatic production authority claimed.
- Icons/controls: consistent Phosphor set, semantic buttons and links, visible focus outline. A passing width state uses a check icon; failed width uses warning. Motion control remains reachable without hiding footer navigation.

## Browser verification

- Desktop intro, separate garment transforms, background parallax, horizontal source → constraint → reviewer chapters, chapter jump buttons and skip link.
- Roll A / Roll B selector changes ruler and baseline fit text; candidate remains subject to other constraints.
- Expandable source workflow changes explanation and callout.
- Mobile menu, vertical chapter access, width result layout and workbench.
- Pause motion removes pin spacers and displays all three chapters vertically. Enable motion restores the narrative. Operating-system reduced-motion branch reviewed in code; OS preference was not changed during this run.
- Existing workbench order revision selector still disables approval for unsupported prior mix. Roll B source retains ID/date/version. Intake fields and explicit local-draft boundary remain present. Previous full reviewer/export/intake verification is retained in `qa/design-qa-v1.md`; those flows were not all resubmitted in this visual refinement.
- Final browser console check: no warnings or errors returned.
- `npm run build`: passed. `npm run test:sites`: 4 passed / 0 failed. Packaged client, server and hosting metadata emitted.

## Checklist and remaining boundaries

- [x] Original brand/logo/favicon retained; no template marks introduced.
- [x] Rich environmental scenes and meaningful scroll choreography.
- [x] Desktop, tablet, mobile, still mode and key controls checked.
- [x] Report and comparison artifacts saved; homepage left open at the start with motion enabled.
- [x] Fictional evidence and human authority boundaries preserved.

P3 follow-up: review animation pacing with the user on their actual device. Cross-browser performance, formal screen-reader audit, OS-level reduced-motion emulation and production backend/integrations are outside this local visual pass. No public deployment or domain connection was requested for this refinement.
