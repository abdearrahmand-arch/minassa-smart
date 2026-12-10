# Minassa Smart — Café · Restaurant · Hôtel

Premium single-page web app for **Minassa**, café-restaurant-hôtel in Fquih Ben Salah, Morocco (opposite Marjane), built for the AWS Amplify "Amplify Your Ideas" hackathon — **Commercial Potential** category.

Live contact: WhatsApp / phone **0684 338 949** · Instagram @minassa.fbs · minassa.fbs@gmail.com

## Features

- **Menu in DH** — 24 dishes across Moroccan plates, grillades, pizzas & burgers, petit déjeuner, desserts and boissons, with photos, tags, search, category filters, sorting (popularity / price) and favourites.
- **Cart + COD checkout** — quantity controls, promo code `MINASSA10` (−10%), delivery 15 DH (free from 150 DH), cash-on-delivery, order sent to the restaurant on WhatsApp with an order number (`MNS-XXXXXX`). Cart persists in `localStorage`.
- **AI assistant (Minassa IA)** — client-side recommendation engine that understands French, Arabic and Darija-style requests: budget ("moins de 50 DH"), vegetarian, spicy, light, family, grillades, poisson, dessert, petit déjeuner… It replies with dish cards that can be added to the cart in one click, and also answers reservation, hours and delivery questions.
- **Reservation** — table, hotel room or event; date, time slots 08:00–23:00, guests, name/phone; confirmation reference (`RES-XXXXXX`) and WhatsApp handoff.
- **FR / AR toggle** — full French and Arabic UI with RTL layout, persisted preference.
- **Premium design** — deep green / sage / gold identity, serif display type, professional SVG icons (no emoji), no blur effects, fully responsive mobile layout, scroll-reveal motion, marquee, reviews, hotel section.

## Tech

Single static file: `index.html` (HTML + CSS + vanilla JavaScript, no build step, no dependencies). Images from Unsplash CDN.

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy on AWS Amplify

1. AWS Console → **Amplify** → *Create app* → *Deploy without Git* (or connect a GitHub repo containing this folder).
2. Upload `amplify-agent-app.zip` (contains `index.html` + this README).
3. Amplify publishes the app on a public `*.amplifyapp.com` URL with HTTPS — keep it live through judging.

## Demo script (< 3 min)

1. Hero → menu, filter "Plats marocains", search "tajine".
2. Ask Minassa IA: *"plat épicé à moins de 70 DH"* → add a suggestion to the cart.
3. Open cart, apply `MINASSA10`, checkout COD → WhatsApp order message.
4. Switch FR → عربي (RTL), then make a reservation for tonight 20:00.
5. Close on the hotel section and contact info.

## Problem & impact

Local restaurants in smaller Moroccan cities still take orders by phone with no menu online. Minassa Smart gives a real local business a premium storefront, an AI concierge that sells while staff are busy, and WhatsApp-native ordering/reservations that match how customers already communicate — zero commission, payment on delivery.
