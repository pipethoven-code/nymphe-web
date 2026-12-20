# Design: Navidad en verano (nymphe.cl)

Chile's Christmas is in summer: the site is a beach-kiosk Christmas. Pink-and-white awning stripes read as both a quitasol and a candy cane.

## Colors
- navy #13296b (brand ink, buttons, night pages, footer) · ink #101d47 · ink2 #3a4670
- pink #e0388c (stripes only) · pinkd #bf1d6e (buttons with white text; hover #9e1459) · pinkl #fde3ef
- sky #cfeaf6 (hero and catalog stage) · sky2 #a9d8ee · sea #1a6f9c (focus ring) · sand #f3e2bd (beach strip under the book) · sun #ffd24d (sun badge, step numbers, copy button)

## Type
- Display: Bricolage Grotesque 600-800, tight tracking (-.02 to -.045em). Self-hosted in fonts/.
- Text: Atkinson Hyperlegible 400/700 (chosen for older readers). Numbers that people copy (account, page counts) use the display face to avoid slashed zeros.

## Components
- `.awning`: striped band + scalloped valance (`--stripe`, `--scallop`). Used on hero top, page headers (`.band`), cover, and footer edge.
- Page header: white pill title over stripes, yellow star badge.
- Product card: navy number pill, navy title, price in display 25px, pink "Lo quiero" pill, dashed divider.
- Sold: grayscale photo, navy rotated "Vendido" pill, struck price, gray button.
- Side arrows: 68px pink circles with white border (52px on phones).
- Covers: sky-to-sand gradient (`.sky`); end pages are a starry navy night (`.night`).

## Motion
One moment: the hero awning drops in (scaleY, ease-out .9s). Page flip from page-flip.js. All off under prefers-reduced-motion.
