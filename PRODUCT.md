# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
People who follow Nymphe on Instagram (@nymphe_chile, @nymphe_navidad) or get the link by WhatsApp, mostly on a phone, looking for a Christmas gift in Chile (Christmas falls in summer). Includes older customers: the owner asked for large page-turning arrows for them. (Inferred from project history; not re-confirmed in an interview.)

## Product Purpose
nymphe.cl shows the Nymphe Chile Christmas 2026 gift catalog (67 numbered products in 11 categories: sunglasses, wallets and card holders, glasses straps, bags and fanny packs, belts, t-shirts, yoga, hats, beauty, beach, handmade earrings) and turns interest into a WhatsApp conversation. Success = visitors tap "Lo quiero" and write on WhatsApp.

## Positioning
A small Chilean family seller with a hand-picked lot of mostly one-of-a-kind branded accessories (iD London, BOBS, Gorillaz by BOBS, Humana, Oakley...) at fixed low prices, sold person to person by WhatsApp, not a web shop with a cart.

## Operating Context
Orders are confirmed by WhatsApp before payment, then paid by bank transfer and the receipt is sent by WhatsApp. Stock is tracked by hand: sold items are marked in the data and stay visible as "Vendido". The owner (a beginner) updates the site by asking Claude; changes are pushed to GitHub Pages.

## Capabilities and Constraints
- Static HTML/CSS/JS on GitHub Pages (repo nymphe-web, branch main, domain nymphe.cl). No build step.
- All product data lives in the `SECCIONES` array inside index.html: number, name, description, price, optional stock (0 = sold). The owner's PDF guide explains how to edit it there, so its shape must stay.
- Page-turning flipbook catalog (owner's chosen format), large side arrows, photo zoom with pinch.
- "Lo quiero" opens WhatsApp +56 9 6424 6901 with the product number and name prefilled; ntfy notification and GoatCounter event on tap.
- Both WhatsApp numbers (+56 9 8153 4645, +56 9 6424 6901) and both Instagram accounts appear in the footer.
- "Cómo comprar" section with real transfer data and a copy button.

## Brand Commitments
Name NYMPHE CHILE. Fairy (hada) logo, navy blue + pink; files in img/ (hada-h.png, hada-blanco.png, hada-icono.png). Spanish (Chile), warm and simple voice. The owner asked to drop brand/clothing claims from this site ("marca chilena con diseño propio" removed).

## Evidence on Hand
Real product photos (img/NN.jpg, zoom versions img/z/NN.jpg), real prices, real transfer data, real Instagram accounts. No testimonials, reviews, shipping times or delivery coverage exist: do not invent them.

## Product Principles
- Every product is findable and askable in two taps.
- Sold items stay visible but clearly unavailable.
- Readable for older eyes: large type, big targets.
- Nothing is published without the owner's approval.

## Accessibility & Inclusion
Older visitors on phones: large controls (44px+), high contrast, no tiny text.
