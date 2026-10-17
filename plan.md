# TestForge implementation plan

## Scope
Separate student and admin experiences in one deployed web project: `/` is student-facing and `/admin` is an admin workspace. Admin imports ClassX-style JSON by file or URL, assigns name/category, previews, publishes/unpublishes and deletes tests. Students only see published tests and can take them in a responsive CBT interface with timer, palette, review marks, submit, score and solutions.

## Architecture
- React + TypeScript + Wouter for routes.
- Browser localStorage repository for demo persistence and a future database-ready normalized `TestRecord` model. The importer preserves the raw question objects and maps `question`, `option_1..10`, `answer`, `solution_text`, marks and metadata.
- HTML content is rendered inside a constrained `.rich-html` surface so bilingual text and remote question images work without changing the imported markup.
- Admin-only navigation lives under `/admin`; the student shell never renders admin controls.
- Seeded demo tests make the experience immediately testable, including a small Mathematics sample modeled after the supplied JSON schema and GK/Science samples.

## Design
Candidate style options: editorial CBT console (0.07); quiet academic ledger (0.06); cobalt operations desk (0.04). Chosen: **editorial CBT console**.
- Design movement: newspaper-like academic editorial UI fused with a precise exam operations console.
- Core principles: navy anchors, generous white reading surfaces, strong status colors, and compact data-dense controls.
- Color philosophy: deep ink/navy builds trust and focus; cobalt signals action; mint and coral make exam states legible at a glance.
- Layout paradigm: asymmetric workspace with a dominant reading column and a persistent side rail/palette; admin uses a left rail and layered content cards.
- Signature elements: clipped-corner navy brand mark, exam status chips, and numbered palette tiles.
- Interaction: every state change is explicit and reversible; publish and submit actions use clear confirmation modals.
- Animation: short 150–220ms lift/fade on cards, no distracting motion during exams.
- Typography: system UI with strong condensed-like uppercase labels and readable 16px question copy.
- Brand essence: “turn any question bank into a calm, credible practice room”; precise, welcoming, dependable.
- Voice: “Build the next practice set.” / “Every answer is a step forward.”
- Wordmark: square cobalt mark containing a white check + grid motif beside TestForge.
- Signature color: cobalt #2563eb against ink #102443.

## Project structure
- `client/src/App.tsx`: route-level shells and feature components.
- `client/src/index.css`: responsive visual system and CBT/admin styles.
- `public/manus-routes.json`: route manifest.
- `plan.md`, `TODO.md`: implementation record.
