# Project memory

## Product intent & audience

- Film studio / production tool web app (single-page, no cover/hero section)
- Users type an idea and generate a film ("Make My Movie"), getting a "Your film is ready" downloadable result
- Two creation views: a simple one-prompt view and an advanced view (with Extras section)
- Audience: creators/producers wanting a premium, polished production interface
- Films pipeline: script writing, voiceover, score, then scenes joined into one downloadable file

## Brand personality & voice

- Premium, professional, polished
- Dark-and-gold luxury aesthetic — refinement, not redesign
- Editorial/modern feel with refined details

## Visual design & UX direction

- **Theme:** dark background with gold accents throughout
- **Exception:** "7-day free trial" button keeps its original green color, not gold
- **Corners:** soft rounded corners (6–10px) on all elements — buttons, cards, inputs, player, boxes
- **Buttons:** gold gradient fills with soft glow; gentle hover lift and glow intensification; pill-shaped subscribe button
- **Inputs:** softer dark background, subtle focus glow, clear placeholders
- **Shadows:** deep natural shadows on cards/panels instead of flat gold outlines
- **Typography:** uppercase section labels with wider letter-spacing; lighter heading weights; tighter line heights
- **Header bar:** clean login/subscribe row with pill gold-gradient subscribe button
- **Components present:** preview player, "film ready" gold announcement box, summary bar, gradient progress bar, timeline, project cards, Free mode switch (under Make My Movie button and in advanced Extras)
- **Interactions:** smooth color transitions on hover for chips, buttons, links

## Decisions, constraints & rationale

- Keep dark-and-gold theme; refine rather than redesign
- Sharp 3px corners replaced with softer radii; flat gold outlines replaced with layered shadows
- 7-day free trial button explicitly kept green per user request; rest of palette remains gold
- **Free mode restored:** it had been disabled in code (noted as "gone"); now a working toggle in both simple and advanced views, persisted across sessions. With Free mode ON, scenes use user's own pictures/clips first, then free stock footage — no paid engine/render credit spent; script, voice, score, and final join still run as usual
- Build verified passing after both styling changes and Free mode restoration

## Open questions & assumptions

- Exact feature set beyond the "film ready" workflow is inferred from UI components
- No explicit brand guidelines or design tokens documented yet
- Responsive behavior and accessibility requirements not yet specified
- Details of the free stock footage source/provider not yet documented
- Green free-trial button's specific shade/interaction details worth documenting if revisited