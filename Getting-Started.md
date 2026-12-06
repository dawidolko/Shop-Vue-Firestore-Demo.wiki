# Getting Started

## Prerequisites

- Node.js with npm (the README says 18 or newer; the Docker build uses Node 20)
- A Firebase project with Cloud Firestore and Email/Password sign-in enabled

## 1. Clone and install

```bash
git clone https://github.com/dawidolko/Shop-Vue-Firestore-Demo.git
cd Shop-Vue-Firestore-Demo
npm install
```

## 2. Point the app at your Firebase project

`src/firebase.js` contains the web config of the original project. Replace the `firebaseConfig` object with the one from your Firebase console (Project settings, Your apps).

## 3. Load the data

Download a service account key (Project settings, Service accounts), save it as `serviceAccountKey.json` in the repository root (it is listed in `.gitignore`), then:

```bash
node importData.js
```

The script writes each JSON file in `database/` into the collection of the same name. Documents with an `id` field keep that id.

## 4. Publish the security rules

Paste [`database/rules.txt`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/database/rules.txt) into the Firestore Rules tab, or deploy it with the Firebase CLI.

## 5. Run

| Command | Script |
| --- | --- |
| `npm run dev` / `npm start` | `vite` (dev server, http://localhost:5173) |
| `npm run build` | `vite build` |
| `npm run preview` | `vite preview` |

There are no tests; `npm test` only prints "no test specified" and exits with an error.

## Start scripts

`start.sh` and `start.bat` run `npm init -y`, `npm install firebase-admin`, `node importData.js`, `npm install` and `npm run dev`. They need `serviceAccountKey.json` in place, and they import the data again every time.

## Docker

```bash
cd .tools/docker
docker compose up -d --build                      # production build on http://localhost:8080
docker compose -f docker-compose.dev.yml up       # Vite dev server on http://localhost:5173
```
