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

## Premium variant

- **Card page:** https://sumrizeventure.github.io/schorschl-signature/schorschl-premium-review-widget.html
- Same text and links; the logo sits on a black "card face" image (`schorschl-card-face.png`,
  graphite with a soft shadow, no chip; now `schorschl-card-face-v2.png`). Source: `card-config-premium.json`.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code. Paste the content of `ghl-code.txt`
(normal card) or `ghl-code-premium.txt` (premium card) into the Send Email editor's source view:
the card as an image linked to the review page, plus the feedback line as an image linked to the email.
