# Chariot Sage

Private retainer website for Indraneel Bhattacharya.

Direction, locked 19 December 2026:
- Solely for retainer clients. Understanding Days is retainer onboarding,
  not a public product.
- Research, domain vision and university direction are visible to clients.
  University and professor names are published only after a reply, an
  offer, or permission.
- Aesthetics and clarity first. Sleek and star-like, not bulky.
  Marcellus display, Cormorant Garamond light italic, Manrope light.
  No bold. Hairlines. Planets as points of light with small italic names.
- Living sky: approximate planetary positions computed in the visitor
  browser, draggable planets, movement wave per function.
  The wave is a conceptual visualisation, not an EEG or medical claim.
- Emonetics is a research interest under development, not yet formalised
  or validated. The natal chart is the conceptual playground, not
  evidence of physical causation.
- No client names, no invented quotes, no public prices without approval.
  No long hyphens or em dashes in copy.

Branch `retainer-sleek-v1` is for review. Nothing merges to main or goes
live without Indraneel's approval.

## Code protection

Honest limit: any HTML, CSS and JavaScript sent to a visitor's browser
can be inspected by that visitor. No website can change that, and
right-click blocking is cosmetic, not security.

Real protection, in order:
1. Make this repository private. It is public today, so the source is
   readable on GitHub without even visiting the site. This is the
   single biggest step. Repository owner action: GitHub repo Settings,
   General, Danger Zone, Change visibility, Make private. Confirm the
   hosting route still works after the change before merging.
2. Production deploy serves a minified build only, no source maps,
   no comments. Readable source stays in the private repo.
3. Proprietary logic moves server-side as it grows: precise ephemeris,
   movement wave parameters and client application handling belong
   behind an API, never in browser code. Browser code stays a thin
   visual layer.
4. LICENSE in this repo: all rights reserved, no reuse without written
   permission.
