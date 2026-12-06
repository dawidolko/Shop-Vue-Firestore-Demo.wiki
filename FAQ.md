# FAQ

### The app loads but shows the wrong data, or none.

`src/firebase.js` points at the original Firebase project. Replace the config with your own project's, run `node importData.js` and publish the rules.

### `node importData.js` fails with ENOENT.

The script reads `serviceAccountKey.json` from the repository root. Download a key from the Firebase console and save it there. Never commit it; it is already in `.gitignore`.

### Running the import twice duplicates documents.

Documents that have an `id` field are written with `set()` under that id, so they are overwritten. Documents without an `id` are added with `add()` and get a new random id each run. The start scripts run the import every time.

### Where is the basket stored?

For a signed-in user, in `users/{uid}/cart`. For a guest, in `localStorage`. The `user_product` collection from the dataset is imported but the cart view does not read it.

### Are the security rules safe for production?

They are permissive: anyone can read every collection, including `payment_details` and `contact_messages`, and any signed-in user can write any document outside `users`. They suit a demo; tighten them before real use.

### Which Firebase SDK version is it?

`package.json` and the lockfile use `firebase` 13.1.0. The README badge says Firebase 9; the modular API used in the code works the same way.

### Do the start scripts change package.json?

They run `npm init -y` and `npm install firebase-admin` first. With an existing `package.json`, `npm init -y` keeps the file but may add default fields. Use `npm install` and `npm run dev` directly if you prefer.

### Which ports are used?

Vite dev server 5173, Docker production image 8080.
