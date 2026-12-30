# World of NLP Shop

- **Live site:** https://shop.world-of-nlp.org/
- **Built for:** Landsiedel NLP Training
- **Role:** Solo
- **Stack / Platform:** Selldone
- **Status:** Live

*Full source code is omitted because this storefront runs on Selldone, a hosted e-commerce platform, with live shop configuration and checkout data.*

## Screenshots

Storefront homepage showing the header navigation (`Aufträge`, `Warenkorb`, `Anmelden`) and the two featured *World of NLP Magazin* bundles:

![World of NLP Shop homepage displaying header navigation and featured print magazine bundles](screenshots/01-home.png)

Product detail page for *Premierenbundle 2025 | (Ausgaben 01–02)* (`/product/753078`):

![Product detail page for Premierenbundle 2025 showing cover graphic, price, and add-to-cart button](screenshots/02-product.png)

Category catalog view (`/print-magazine-category`) with sorting/filter controls and both available print magazine bundles:

![World of NLP Magazin category page listing both available bundles with sort and filter toolbar](screenshots/03-catalog.png)

## What was the main goal?

`shop.world-of-nlp.org` is a German-language online storefront for *World of NLP* print magazines. Right now the catalog focuses on physical magazine bundles (*Premierenbundle 2025* and *Jahresbundle 2026*), alongside links pointing visitors back to the NLP events portal and legal pages.

## What I actually worked on

I set up and managed this storefront solo.

## Tools used and why

The shop runs on Selldone, which renders a Vue 3 / Vuetify 3 storefront out of the box and handles product pages, cart/orders UI, CDN image hosting, and the homepage page builder. The footer copyright is white-labeled to World of NLP using Selldone's copyright-mark option.

