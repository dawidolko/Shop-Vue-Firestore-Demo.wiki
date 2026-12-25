# Architecture

There is no server code. The Vue app talks to Firebase from the browser; the security rules are the only access control.

## Folder structure

```text
Shop-Vue-Firestore-Demo/
├── database/            # JSON dataset (one file per collection) and rules.txt
├── importData.js        # firebase-admin loader for database/*.json
├── public/              # w3.css, accessibility panel
├── src/
│   ├── firebase.js      # initializeApp, Auth, Firestore, Analytics
│   ├── stores/auth.js   # Pinia store around the Firebase user
│   ├── router/index.js  # routes and the requiresAuth guard
│   ├── layouts/         # shared shell
│   ├── views/           # Home, Category, Brand, ProductDetail, Cart, About, Contact,
│   │                    # Help, Support, Error, Auth (Login, Register, Panel, Settings)
│   └── assets/          # logo and product images
├── docs/                # documentation, presentation, screenshots
└── .tools/docker/       # Dockerfile, compose files, nginx.conf
```

## Firestore collections

| Collection | Holds |
| --- | --- |
| `products` | Catalogue |
| `users` | Profiles; each user also has a `cart` subcollection used by the app |
| `user_product` | Basket lines from the imported dataset |
| `purchases` | Completed orders |
| `shipping_details`, `invoice_details`, `payment_details` | Data captured at checkout |
| `newsletter` | Sign-ups |
| `contact_messages` | Contact form messages |

![Firebase console with the nine Firestore collections of the shop](https://raw.githubusercontent.com/dawidolko/Shop-Vue-Firestore-Demo/main/docs/img/firebase.png)

## Security rules

From `database/rules.txt`: everyone may read every document; a document in `users/{userId}` may be written only by the signed-in user with that uid; any other document may be written by any signed-in user.

## Data flow

```mermaid
flowchart LR
    J[database/*.json] -->|node importData.js, service account| F[(Cloud Firestore)]
    V[Vue app] -->|Firebase Auth| A[Firebase Authentication]
    V -->|read: anyone, write: signed in| F
    V -->|guest basket| L[localStorage]
```
