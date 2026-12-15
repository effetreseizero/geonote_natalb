# Geonote NaturAlbania

Geonote is an Ionic app for recording and reviewing environmental field observations. A geonote can include a location, observation date, written notes, up to three photos, and a position selected on a map or obtained from the device.

The app sits in the context of CELIM's NaturAlbania project, which worked to strengthen the protection and sustainable management of Albania's natural heritage and protected areas. The project addressed both inland and coastal environments: the GREEN coAL-Ition focused on river and mountain areas, including the Vjosa, while the BLUE coAL-Ition addressed coastal ecosystems, sea turtle protection, and sustainable tourism. The NaturAlbania project was running from September 2020 to March 2023.

## What the app does

- Lets users create, edit, and manage their geonotes.
- Captures observation details and location, with GPS support.
- Attaches up to three photos to an observation.
- Shows public observations and provides a management workflow for submitted, review, public, and archived records.
- Supports account registration and sign-in; protected areas require a signed-in user with a verified email address.


## Technology

- Ionic 5 and Angular 10
- Capacitor 2 for the Android app
- Firebase Authentication, Cloud Firestore, and Cloud Storage
- OpenLayers for maps

## Set up locally

Install Node.js and npm, then install the project dependencies:

```sh
npm install
```

### Configure Firebase

The app imports `firebaseConfig` from `src/app/credentials.ts`. This file is intentionally excluded from Git. Create it using the Firebase web app configuration for the Firebase project you intend to use:

```ts
export const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_AUTH_DOMAIN',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_STORAGE_BUCKET',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  appId: 'YOUR_APP_ID'
};
```

Enable the Firebase Authentication providers needed by your deployment and configure Firestore and Storage security rules for your app's users and administrators. Do not commit `src/app/credentials.ts` or loosen security rules to make local development work.

### Run the app

Start the development server:

```sh
npm start
```

Open the local URL printed by the Angular CLI. To create a production build:

```sh
npm run build
```

## Android

After building the web app, sync it to the included Capacitor Android project and open it in Android Studio:

```sh
npm run build
npx cap sync android
npx cap open android
```

## Firebase Hosting

Firebase Hosting is configured to serve the production build from `www` and route app paths to `index.html`. The repository's `.firebaserc` sets `natalb-geonote` as the default Firebase project. With the Firebase CLI installed and authenticated, deploy with:

```sh
npm run build
firebase deploy --only hosting
```

To deploy to a different Firebase project, select or configure the appropriate project before deploying.
