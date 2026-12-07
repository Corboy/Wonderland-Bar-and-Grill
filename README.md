# Wonderland Bar & Grill: Digital Menu and WhatsApp Ordering

A digital menu and ordering site for Wonderland Bar & Grill in Dar es Salaam. Diners can search the food and drinks menu, build a basket and prepare an order message for WhatsApp. The site does not process payment or confirm fulfillment.

## Run locally

Use Node.js 22 LTS or newer and npm. 

```sh
git clone https://github.com/Corboy/Wonderland-Bar-and-Grill.git
cd Wonderland-Bar-and-Grill
npm ci
npm run dev
```

Open <http://localhost:8080>. The app uses React 18, TypeScript, Vite and Tailwind CSS. No service setup is required for the existing menu and order-draft flow.

## Where to make changes

- `src/data/wonderland-menu.ts` is the Wonderland menu. The legacy filename `src/data/golden-fork-menu.ts` re-exports it for the existing menu component.
- `src/config/business.ts` contains the address, hours and WhatsApp destination. Keep public contact metadata in `index.html` aligned.
- `src/contexts/CartContext.tsx` manages the basket; `src/components/OrderSection.tsx` builds the order with a Wonderland reference.
- Wonderland artwork lives in `public/brand/`; the browser icon and web manifest live in `public/`.

## Check and build

```sh
npm run test
npm run lint
npm run build
npm run preview
```

In a mobile viewport, add a dish and a drink, update their quantities, and verify the WhatsApp draft points to Wonderland without sending it. The production build is written to `dist/`. Use a static host that rewrites client-side routes to `index.html`.

## Ownership

The repository retains legacy Golden Fork materials. Their existing notice remains: © Golden Fork — Swahili Cuisine. All rights reserved.
