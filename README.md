# Supermarket Debt Management System

A real-time, Arabic RTL web application designed for supermarkets and retail stores to track customer credit purchases (Ajel), record repayments, manage staff permissions, and monitor daily and monthly balances.

## Architecture & Tech Stack

This project is intentionally built as a **zero-build, single-file (`index.html`) application** using CDN dependencies for fast setup, simple hosting, and zero bundler overhead.

- **Frontend:** HTML5, Vanilla JavaScript (ES Modules), Tailwind CSS (CDN with `dark` mode support), Google Fonts (`Cairo`)
- **Backend & Database:** Firebase JS SDK `v10.12.2` (CDN) — Cloud Firestore, Firebase Authentication (Google & Anonymous), Firebase Analytics
- **Security & PWA:** WebAuthn (`PublicKeyCredential`) platform biometric lock, dynamic Web App Manifest (per shop & role), Service Worker registration, `beforeinstallprompt` install banner

## Repository Structure

```text
.
├── index.html      # Complete single-file application (UI + Firebase client logic)
├── .env.example    # Reference checklist of required Firebase & contact placeholders
├── .gitignore      # Prevents committing local config files and secrets
└── README.md       # Project documentation and setup guide
```

> **Note:** Because this is a static zero-build HTML file, browsers do not automatically load `.env` files. `.env.example` serves purely as a reference list of the values you need to replace directly inside `index.html`.

## Features

- **Role-Based Access Control (3 Roles)**
  - **Admin (Owner):** Signs in with Google, registers the shop, manages customers and workers, controls worker permissions (`canPay`, `canDelete`, `canTrash`, `suspended`), uploads/removes compressed worker avatars (client-side Canvas JPEG compression), edits/deletes members and transactions, and permanently deletes items from the trash bin.
  - **Worker (Staff):** Joins via a single-use invite link, unlocks the session with device biometrics (WebAuthn), invites new customers, views/filters transactions, logs credit sales (and repayments if `canPay` is enabled), edits entries, and deletes entries (soft-delete to trash if `canTrash` is enabled, or direct delete if `canDelete` is enabled).
  - **Customer:** Joins via a single-use invite link with a read-only personal statement showing total purchases, total repayments, remaining balance, and transaction history.
- **Real-Time Synchronization:** Live Firestore `onSnapshot` listeners keep balances, transaction logs, member lists, subscription status, and trash records synced across devices.
- **Atomic One-Time Invites & Soft-Delete Recovery:** Uses Firestore `runTransaction` to ensure invite links can only be consumed once and to safely move/restore transactions between `transactions` and `deleted_transactions`.
- **Filtering & Analytics:** Live search across transactions and accounts, daily/monthly summary cards (credit issued, repayments collected, operation count), a day/month filter modal, and customer repayment progress bars.
- **Subscription & Staff Limits:** Monitors shop activation status, expiration (`expiresAt`), and `maxWorkers` limit in real time, with configurable support/WhatsApp contact actions.
- **UX & Resilience:** Dark/light theme toggle, offline connectivity banner, Web Audio & haptic feedback on logged operations, live clock, and remote update notifications via `freelancer_config/app_meta`.

## Firestore Collections

No manual schema creation is required; collections are created automatically as you use the app:

- `shops` — Store metadata, owner info, subscription `status`, `expiresAt`, and `maxWorkers`
- `members` — Customer and worker records, permission flags, suspension state, and worker avatars
- `invites` — Single-use onboarding links (`used`, `usedAt`, `nonce`)
- `transactions` — Active credit purchases (positive amounts) and repayments (negative amounts)
- `deleted_transactions` — Soft-deleted operations awaiting restore or permanent deletion
- `freelancer_config` — Optional `app_meta` document (`version`, `note`) used for remote update banners

## Setup & Local Run

### 1. Create and Configure Firebase
1. Open the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Add a **Web App** to the project and copy your `firebaseConfig` credentials.
3. Go to **Authentication → Sign-in method** and enable both:
   - **Google** (for Owner login and registration)
   - **Anonymous** (for invited Worker and Customer sessions)
4. Go to **Firestore Database** and click **Create database**. (You can use Test Mode temporarily while testing locally, then apply proper security rules before production.)

### 2. Replace Placeholders in `index.html`
Using `.env.example` as your reference checklist, open `index.html` and replace the following placeholders with your own values:

- `firebaseConfig`:
  - `YOUR_FIREBASE_API_KEY`
  - `YOUR_PROJECT_ID` (in `authDomain`, `projectId`, and `storageBucket`)
  - `YOUR_MESSAGING_SENDER_ID`
  - `YOUR_APP_ID`
  - `YOUR_MEASUREMENT_ID`
- Support & Integration Values:
  - `YOUR_PHONE_NUMBER` — Support phone number displayed in subscription and worker-limit modals
  - `YOUR_WHATSAPP_NUMBER` — WhatsApp number in international format without `+` (e.g., `201xxxxxxxxx`)
  - `YOUR_FREELANCER_PANEL_URL` — Return URL used by the optional freelancer inspection banner

### 3. Serve Over `localhost`
Do **not** open `index.html` directly via `file://`. ES Modules, Google popup authentication, Service Workers, and WebAuthn require an `http://localhost` (or HTTPS) origin.

**Option A — VS Code Live Server**
1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and select **Open with Live Server**.

**Option B — Python HTTP Server**
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### 4. Register & Activate the First Shop
1. Click **المتابعة باستخدام Google** (Continue with Google).
2. Enter the shop name, owner name, and phone number, then submit.
3. By default, newly registered shops start with `status: "pending_subscription"` and display an activation lock screen.
4. In **Firebase Console → Firestore Database → `shops`**, open the new shop document and set:
   - `status`: `"active"`
   - `expiresAt`: `0` (no expiration) or a future Unix timestamp in milliseconds
5. Click **تحديث الحالة** (Refresh Status) in the app to enter the dashboard.

### 5. Invite Workers & Customers
1. Open the **الدعوات** (Invites) tab and switch to **حساب جديد** (New Account).
2. Choose **Customer** or **Worker**, fill in the name/phone (and permissions for workers), and generate the invite link.
3. Open the generated URL (`?invite=...&shop=...&mode=...`) in an incognito window or another device to test that role. Each link can only be used once.

## Security Notes (Before Production)

- **Never commit real credentials:** Keep real Firebase keys and personal contact information out of public repositories, or move runtime configuration into an untracked file/environment layer during deployment.
- **Enforce server-side Firestore Security Rules:** UI-level permission checks are not a security boundary. Before going live, replace Test Mode with strict Firestore Security Rules that enforce shop isolation (`shopId`), role privileges, and immutable audit fields.
- **Review debug/inspection URL flags & XSS hardening:** For public production deployments, remove or gate URL-based inspection parameters (`fl_bypass`, `fl_inspect`) and escape user-supplied strings before rendering them with `innerHTML`.
- **Replace the Tailwind CDN** with a compiled stylesheet if deploying at scale.
- **WebAuthn & Popups:** In production, serve over HTTPS and ensure your deployment domain is added to **Firebase Console → Authentication → Settings → Authorized domains**.
