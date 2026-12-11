<p align="center">
  <img src="images/hero.jpg" alt="Orbita – Angular fashion storefront UI kit" width="100%">
</p>

<h1 align="center">Orbita – Angular 22 Multi-Vendor Fashion Storefront UI Kit</h1>

<p align="center">
  <b>Seller shops · wallet &amp; loyalty · product Q&amp;A · dark mode · Arabic RTL · any backend</b><br>
  60+ pages for fashion, sneaker and lifestyle stores
</p>

<p align="center">
  <a href="https://orbita-ui-kit.agarwal-lucky93.workers.dev"><b>▶ Live demo</b></a> ·
  <a href="https://youtu.be/mDXyQH5D_Mk"><b>▶ Video tour</b></a> ·
  <a href="https://www.codester.com/items/78242/orbita-angular-fashion-storefront-ui-kit"><b>Get the source on Codester</b></a> ·
  <a href="docs/CUSTOMIZATION.md"><b>Customization guide</b></a>
</p>

> **This repository is a preview only**: screenshots, short clips and documentation. The source code is sold on Codester.
> Orbita is a **front-end UI kit**. It runs on demo data and connects to your backend through typed adapters and an OpenAPI contract. A ready-made backend is coming soon.

Demo login: `demo@orbita.store` / `demo1234`

---

## Features

**Storefront**
- 3 editorial home pages, shop with URL filters (brand, colour, size, price, rating) and sort
- Product page: image zoom lens and fullscreen pinch zoom, colourways, sizes, delivery dates, limited-time deals, optional 3D viewer
- “Try the Look” lookbook, bag with save-for-later and share, 3-step checkout
- Account: orders, tracking, returns, addresses, profile, reviews with photos

**Marketplace & after-sales (v1.5)**
- Seller shop pages: banner, rating, follow, products, policies, shop reviews, plus “Sold by” on every product
- Brand pages (A–Z index + a page per brand)
- Product questions & answers with helpful votes and “Awaiting answer”
- Cancel a whole order or single items before shipping, with refund to card or wallet
- Help widget (quick answers, chat, WhatsApp) and support tickets with attachments
- Notification centre with unread badge and preferences
- Wallet, loyalty tiers, refer & earn, usable at checkout
- Legal pages: privacy, terms, shipping, refunds, cookies

**Quality**
- Light and dark themes from one token file, English and Arabic with full RTL
- SSR / fully static / SPA builds; Cloudflare, Netlify, Vercel and Firebase configs
- Unit, end-to-end and accessibility tests

## In motion

| Store tour | Marketplace | Dark mode + RTL |
| :-: | :-: | :-: |
| <img src="images/gifs/1-tour.gif" width="260" alt="Store tour"> | <img src="images/gifs/2-marketplace.gif" width="260" alt="Seller shop and Q&A"> | <img src="images/gifs/3-dark-rtl.gif" width="260" alt="Dark mode and Arabic RTL"> |

## Videos

| | |
|---|---|
| ▶ **Full demo** | https://youtu.be/mDXyQH5D_Mk |
| 📱 Short – 60+ pages in 30 seconds | https://youtube.com/shorts/qWeetD8ST2s |
| 📱 Short – Seller shops, Q&A and wallet | https://youtube.com/shorts/XsqfCkdsf5g |
| 📱 Short – Dark mode + Arabic RTL | https://youtube.com/shorts/ETtsfSkIOUQ |

## Screenshots

<img src="images/screens/01-home.jpg" alt="Home pages" width="100%">
<img src="images/screens/02-product.jpg" alt="Product page with zoom" width="100%">
<img src="images/screens/03-lookbook.jpg" alt="Try the Look" width="100%">
<img src="images/screens/04-marketplace.jpg" alt="Seller shops and product Q&A" width="100%">
<img src="images/screens/05-dark-rtl.jpg" alt="Dark mode and Arabic RTL" width="100%">

| Seller shop | Cancel an order | Wallet & loyalty |
| :-: | :-: | :-: |
| <img src="images/screens/06-seller-shop.jpg" alt="Seller shop"> | <img src="images/screens/07-cancel-order.jpg" alt="Cancel order"> | <img src="images/screens/08-wallet.jpg" alt="Wallet"> |
| **Notifications** | **Support ticket** | **Checkout** |
| <img src="images/screens/09-notifications.jpg" alt="Notifications"> | <img src="images/screens/10-support-ticket.jpg" alt="Support ticket"> | <img src="images/screens/11-checkout.jpg" alt="Checkout"> |

**On phones**

<p>
  <img src="images/screens/m1-product.jpg" width="200" alt="Product page on mobile">
  <img src="images/screens/m2-bag.jpg" width="200" alt="Bag on mobile">
  <img src="images/screens/m3-seller.jpg" width="200" alt="Seller shop on mobile">
  <img src="images/screens/m4-chat.jpg" width="200" alt="Help chat on mobile">
</p>

## Design system

<img src="images/banners/04-colour-scheme.png" alt="Colour scheme: light and dark tokens" width="100%">

## Backend-ready

<img src="images/banners/08-backend.png" alt="Plug in any API" width="100%">

- Pages talk to ~30 typed contracts; choose `dataSource: 'mock' | 'http' | 'custom'` in `kit.config.ts`
- Generic REST adapter with response mappers; OpenAPI 3 contract with 76 operations and real examples
- Step-by-step guide: [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md)

## Tech stack

Angular 22 (standalone components, signals, zoneless) · Angular SSR · Tailwind CSS v4 · Transloco (i18n) · Three.js (optional 3D) · GSAP / Lenis motion · Vitest · Playwright + axe

## Links

- Live demo: https://orbita-ui-kit.agarwal-lucky93.workers.dev
- Video tour: https://youtu.be/mDXyQH5D_Mk
- Source code (Codester): https://www.codester.com/items/78242/orbita-angular-fashion-storefront-ui-kit

## Licence

Screenshots, clips and artwork © Orbita Studio. All rights reserved. They may not be reused without permission.
The code is sold on Codester under the Codester licence. This repository contains no source code.
All brand, seller and customer names in the demo are fictional.
