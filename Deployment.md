# Deployment

There is no CI workflow or hosting config (no Firebase Hosting, Pages or Vercel files) in the repository. The app runs locally or in Docker; it is shown in a [video demo on YouTube](https://www.youtube.com/watch?v=WTi2i2wHPt0).

## Docker image

[`.tools/docker/Dockerfile`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/.tools/docker/Dockerfile) is a two-stage build:

1. `node:20-alpine`: `npm ci` and `npm run build`
2. `nginx:1.27-alpine`: serves `dist/` with [`nginx.conf`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/.tools/docker/nginx.conf), with a health check on `/`

[`docker-compose.yml`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/.tools/docker/docker-compose.yml) runs it on port 8080. [`docker-compose.dev.yml`](https://github.com/dawidolko/Shop-Vue-Firestore-Demo/blob/main/.tools/docker/docker-compose.dev.yml) runs the Vite dev server in `node:20-alpine` on port 5173 with the repository mounted.

The Firebase config is compiled into the bundle from `src/firebase.js`, so change it before building.

## Configuration

There are no environment variables. Configuration lives in:

| File | Purpose |
| --- | --- |
| `src/firebase.js` | Firebase web app config (project id, auth domain, app id and so on) |
| `serviceAccountKey.json` | Service account for `importData.js`; not in the repository, ignored by Git |
| `database/rules.txt` | Firestore security rules to publish in the console |
