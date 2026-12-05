# FESTORA

FESTORA is a campus events starter project for discovering events, registering as a student, and publishing events as an administrator. It includes a responsive landing page, Firebase Authentication, Firestore, and an optional Gemini-powered Firebase Function.

> This is a starter project, not a deployed service. You need to configure your own Firebase project before authentication and event features will work.

## Features

- Responsive landing page with event cards and animated visual effects
- Student registration and sign-in with Firebase Authentication
- Student and administrator dashboards
- Event publishing for administrators and event registration for students
- Firestore security rules
- Optional Gemini chatbot backend using a Firebase Function

## Project structure

```text
css/                 Shared styles and motion effects
functions/           Firebase Functions backend
js/                  Firebase, authentication, and application modules
pages/               Login, registration, and dashboard pages
firestore.rules      Firestore access rules
index.html           Landing page
README_FIRST.txt     Additional setup walkthrough
```

## Run locally

1. Open this folder in VS Code.
2. Install the **Live Server** extension.
3. Open `index.html` with Live Server.

The public landing page can be previewed before Firebase is configured. Authentication and database features require the setup below.

## Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/) and add a Web App.
2. Copy the web app configuration into `js/firebase.js`, replacing the `YOUR_...` placeholders.
3. In Firebase Authentication, enable **Email/Password** sign-in.
4. Create a Firestore database.
5. Publish the rules from `firestore.rules` in the Firestore Rules panel.

The Firebase web configuration is used by the client app. Do not put service-account keys, private keys, or other server credentials in browser files. Firestore rules must protect your data.

### Create an administrator

Public registration creates student accounts only. To promote a trusted administrator:

1. Register and sign in with the account.
2. In Firebase Console, open Firestore's `users` collection.
3. Find the document whose ID matches the account's Firebase Authentication UID.
4. Change its `role` field from `student` to `admin`.
5. Sign out and sign back in.

Never expose administrator role selection in public registration.

## Optional Gemini Function

The function requires Node.js 20, Firebase CLI, a billing-enabled Firebase project, and a Gemini API key.

1. Install and sign in to [Firebase CLI](https://firebase.google.com/docs/cli):

   ```sh
   npm install -g firebase-tools
   firebase login
   firebase use --add
   ```

2. Install the function dependencies and set the API key as a Firebase secret:

   ```sh
   cd functions
   npm install
   cd ..
   firebase functions:secrets:set GEMINI_API_KEY
   ```

3. Deploy the function:

   ```sh
   firebase deploy --only functions
   ```

Enter the Gemini key only at the secure Firebase CLI prompt. Never add it to frontend code or commit it to GitHub. The chatbot module is included, but chatbot widget markup is not currently added to the pages.

## Before publishing

- Replace all `YOUR_...` values in `js/firebase.js` with your own Firebase web app configuration.
- Keep API keys for server-side services and private credentials out of the repository.
- Review Firestore rules for your deployment.
- `.gitignore` excludes local `.env` files and `node_modules`.

For the extended walkthrough and current limitations, see [`README_FIRST.txt`](README_FIRST.txt).
