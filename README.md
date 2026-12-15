# mathewcosta.com

Serve the static site with `python3 -m http.server 4173 --bind 127.0.0.1 --directory public`.
Deploy only `public/`. No build step is required.

To change the portrait, replace `public/assets/portrait.png` with a transparent,
front-facing cutout with a similar crop (481 × 632). The site applies grayscale
and the fade in CSS. The Japanese font contains only a subset of characters.
