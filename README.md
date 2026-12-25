# BSCL Tools — Sales Management System

A mobile-first React + Firebase starter application. UI language: English. Currency: BDT. Friday is excluded from working-day estimates.

## Included
- Email/password login for Admin and SR accounts
- Admin-created SR accounts, dynamic SR list, activate/deactivate
- Daily sales entry
- Target, total sales, achievement %, target gap, and estimated RDT
- Sales ledger and SR summary reports
- Target changes do not overwrite daily sales history

## Important setup
This project is source code, not a deployed live website. You must connect it to your Firebase project and publish it.

### 1. Create Firebase Web App config
In Firebase Console, open project `sales-management-7864` → Project settings → Your apps → Web app. Copy the Firebase config into `src/firebase.js`, replacing `YOUR_API_KEY`, `YOUR_MESSAGING_SENDER_ID`, and `YOUR_APP_ID`.

### 2. Enable Authentication
Firebase Console → Authentication → Get started → Sign-in method → enable Email/Password.

### 3. Create Firestore
Firebase Console → Firestore Database → Create database. Start in production mode, then publish the included `firestore.rules`.

### 4. Create the first Admin login
Authentication → Users → Add user. Create the admin email and password.
Then Firestore → Start collection `users` → document ID must be the exact Authentication UID of that admin user. Add fields:
- `name` (string): Admin
- `email` (string): the admin email
- `role` (string): admin
- `active` (boolean): true

Do not create an Admin profile from the public app. The first Admin is provisioned manually in Firebase Console.

### 5. Run locally or deploy
Install Node.js, then:
```bash
npm install
npm run dev
```
For a free hosting tier, import this folder into a GitHub repository and deploy it on Vercel. Add no server secrets to the frontend; Firebase web config is intended for client apps. Firestore rules are essential.

## Notes / current scope
- RDT currently uses remaining calendar workdays in the next 31 days, excluding Fridays. This should be aligned to the team's actual month-end reporting calendar before production use.
- Reports currently show the full sales ledger and summary; date-filtered weekly reports and achievement milestone forecasts are the next implementation step.
- SR account creation uses a secondary Firebase client Auth instance. Test it in your Firebase project before real use.
- Never share passwords in a public group. Use unique passwords and disable accounts when staff leave.
