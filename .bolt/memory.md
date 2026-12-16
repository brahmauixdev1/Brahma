# Project memory

## Product intent & audience

- Personal developer/designer portfolio site (single-page `index.html`) showcasing the owner's work and experience to potential clients/employers.
- Portfolio (`#portfolio`) intentionally limited to four items: Chandan Enterprises app (`chandan-enterprises-app.vercel.app`), inspireshi.com, frenzyfruit.in, and a BrahmaUIXDev card (whose action link points to WhatsApp per Step 1, not its own site URL).
- Owner: ~6+ years experience across dev and design ("6+ YRS • DEV × DESIGN" badge).

## Brand personality & voice

- Confident, personal, craft-focused; blends engineering and design identity ("Code Build Innovate").
- Professional tone with a personal touch (hero uses the owner's own desk portrait).

## Visual design & UX direction

- Navy & Gold palette; metallic gold accent `#d4af37` used for borders and pill badges.
- Hero: two-column layout — text left, `.hero-visual` image card right; portrait photo styled with `object-fit: cover; object-position: center top; border-radius: 22px` inside a 2px solid `#d4af37` card, with bottom-right gold pill badge `6+ YRS • DEV × DESIGN`.
- Project card previews use browser-frame style (`.browser-shot`) with `object-position: top center` when real screenshots are available; Navy & Gold stylized placeholders otherwise.
- `#skills`: React.js under Development; Vercel under CMS & Platforms.
- `#contact`: below `.contact-grid` sits a Navy Blue form card (`#0E224A` bg, `#1B366B` border, 20px radius, 720px max-width, centered) with Full Name, Phone/WhatsApp, Email, Project Type dropdown, Project Details textarea; gold "Send Inquiry on WhatsApp →" submit builds a `wa.me` prefilled-message link (owner's WhatsApp number, on-site public contact); secondary mailto fallback to the owner's email; plus a confirmation notice. Old standalone "Start a Project →" button removed.
- Must render cleanly on both desktop and mobile; face should stay in frame at all sizes (top-anchored image crops).

## Decisions, constraints & rationale

- Only one image (personal desk portrait) was attached, so Card 1 (Chandan Enterprises) keeps its Navy & Gold preview placeholder instead of a real screenshot.
- Old café/stand-in hero photo fully removed, including its styling traces.
- No FYLabs or other extraneous apps in the portfolio — verified clean.
- Contact form edits were applied via targeted search/replace (not full-file rewrite) to preserve large embedded base64 website preview images in `index.html`; final structural check confirmed embedded image count unchanged.

## Open questions & assumptions

- Chandan Enterprises app screenshot still pending; replace the `.browser-shot` placeholder in Card 1 when provided.
- BrahmaUIXDev card's WhatsApp link vs. its own site URL — user confirmed WhatsApp link in Step 1; may revisit.
- Verify final look across devices after further visual steps.