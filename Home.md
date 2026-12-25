# Shop - Vue + Firestore

![Shop - Vue + Firestore: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Shop-Vue-Firestore-Demo/images/banner.jpg)

A Vue 3 online store with no backend server: the app reads and writes Cloud Firestore directly, Firebase Authentication handles sign-in, and Firestore security rules decide who may write. It is the Firestore counterpart of a classic API-backed storefront, made for a non-relational databases course.

The repository ships the dataset as JSON files in `database/` plus an import script (`importData.js`) that loads them into a fresh Firebase project.

**Video demo:** [YouTube walkthrough](https://www.youtube.com/watch?v=WTi2i2wHPt0)

## Features

- Catalogue, category and brand views, product pages
- Email/password registration and login with Firebase Authentication; session in a Pinia store
- Basket: a Firestore `cart` subcollection per signed-in user, `localStorage` for guests
- Checkout data written to separate collections (shipping, invoice, payment), purchases listed in the account panel
- Newsletter sign-up and contact form stored in Firestore
- About, help, support, settings and a 404 view; guarded routes for settings, panel and checkout
- An accessibility panel on every page (text size, contrast, font, motion)

![Product grid with search and the add to cart button](https://raw.githubusercontent.com/dawidolko/Shop-Vue-Firestore-Demo/main/docs/img/main.png)

![Product page of a laptop with price, discount and quantity](https://raw.githubusercontent.com/dawidolko/Shop-Vue-Firestore-Demo/main/docs/img/details.png)

![Admin panel with the paginated product table](https://raw.githubusercontent.com/dawidolko/Shop-Vue-Firestore-Demo/main/docs/img/paneladmin2.png)

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | Vue 3, Vue Router 4, Pinia 2, Vite 5 |
| Data and auth | Firebase JS SDK (`firebase` ^13.1.0): Firestore, Authentication, Analytics |
| Data import | firebase-admin ^13.2.0 (`importData.js`) |
| Styles | W3.CSS (`public/w3.css`), Sass; Tailwind CSS, PostCSS, Autoprefixer as dev dependencies |
| Container | Docker: Node 20 build, nginx 1.27 serving `dist/` |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Documentation and a presentation are in [`docs/`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/tree/main/docs). License: MIT, see [LICENSE](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/LICENSE); image notes in [CREDITS.md](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/CREDITS.md).
