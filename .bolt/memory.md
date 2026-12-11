# Project memory

## Product intent & audience

- Film studio / production tool web app (single-page, no cover/hero section)
- Users type an idea and generate a film ("Make My Movie"), getting a "Your film is ready" downloadable result
- Two creation views: a simple one-prompt view and an advanced view (with Extras section)
- Audience: creators/producers wanting a premium, polished production interface
- Films pipeline: script writing, voiceover, score, then scenes joined into one downloadable file
- Narration can be user-recorded: mic recording (plus upload option) in a "My voice" section; recording becomes the film's voice automatically
- "Fill in the gaps" feature: detects where user's narration stops, lets user nudge that point (earlier/later, preview last 20 seconds), then engine reads the remainder in a voice clone of the user; user recording plays first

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
- **Components present:** preview player, "film ready" gold announcement box, summary bar, gradient progress bar, timeline, project cards, Free mode switch (in both views), "My voice" section with Record/Upload buttons and audio playback, "Fill in the gaps" gold button, "Continue my film" gold button
- **Interactions:** smooth color transitions on hover for chips, buttons, links

## Decisions, constraints & rationale

- Keep dark-and-gold theme; refine rather than redesign
- Sharp 3px corners replaced with softer radii; flat gold outlines replaced with layered shadows
- 7-day free trial button explicitly kept green per user request; rest of palette remains gold
- **Free mode:** working toggle in simple and advanced views, persisted across sessions. With Free mode ON, scenes use user's own pictures/clips first, then free stock footage — no paid engine/render credit spent; script, voice, score, and final join still run
- **Mic recording & fill-in-the-gaps:** added to simple view (also works in advanced view); recorded audio is used as the film's voice, with engine voice-clone completing remaining narration after user's confirmed stopping point
- **Resume flow:** "Continue my film" button appears above Make My Movie when a run was interrupted (page closed, credit ran out, reload); it generates only missing scenes, preserves completed work, then joins the film
- Build verified passing after styling, Free mode, and narration/resume additions

## Open questions & assumptions

- Exact feature set beyond the "film ready" workflow is inferred from UI components
- No explicit brand guidelines or design tokens documented yet
- Responsive behavior and accessibility requirements not yet specified
- Free stock footage source/provider not yet documented
- Voice-clone engine details (provider, consent/voice-capture requirements) not yet documented
- Whether mic recording UI should also appear more prominently in the advanced view
- Green free-trial button's specific shade/interaction details worth documenting if revisited