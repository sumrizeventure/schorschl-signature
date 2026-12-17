# Schorschl Kleinkunstkneipe: Google review card

Card for an email signature that opens the Schorschl's Google review page.

- **Card page:** https://sumrizeventure.github.io/schorschl-signature/schorschl-review-widget.html
- Install (Gmail): open the page in Chrome, don't click the card, press Ctrl+A then Ctrl+C,
  paste into Gmail > Settings > General > Signature, save.

**Keep this repo public and never rename or delete the images**
(`schorschl-logo.png`, `google-g.png`): every email already sent loads them from here.
To change the logo, add a new file (e.g. `schorschl-logo-v2.png`) and make a new signature.

`card-config.json` is the source for the card (`render_card.py` in the email-review-widget
skill). Since the sharp logo arrived, the cards use `schorschl-logo-v2.png` and
`schorschl-card-face-v2.png`; the older soft images stay online for emails already sent.

## Premium variant ("Twin" design since Dec 2026)

- **Card page:** https://sumrizeventure.github.io/schorschl-signature/schorschl-premium-review-widget.html
- Same text and links. The logo sits on a black "card face" image with a layered shadow
  (`schorschl-card-face-v4.png`, make_card_face.py `--finish luxe`, no light edge).
- The button is its "twin" (same 13px corners and 236px width, black gradient) and is an
  **image** (`schorschl-cta-v1.png`, 284x70, same width as the card face so both scale together):
  Gmail's dark mode on phones flips HTML text colors but not gradients, which made the text of
  an HTML gradient button unreadable.
- Source: `card-config-premium.json`. Its `button`, `card_radius`, `card_shadow` etc. keys need
  the twin-capable `render_card.py` (being added to the skill); older renderers ignore them.
- Older premium images (`schorschl-card-face.png`, `-v2`, `-v3`) stay online for emails already sent.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code. Paste the content of `ghl-code.txt`
(normal card) or `ghl-code-premium.txt` (premium card, still the pre-Twin design) into the Send Email editor's source view:
the card as an image linked to the review page, plus the feedback line as an image linked to the email.
