# Oja POS

**A Lightning-ready till for African market traders and POS agents.**
Accept Bitcoin over Lightning priced in naira, straight to the merchant's own wallet. Take card, transfer and cash too, and sell airtime, data, TV and electricity from the same screen.

[Live app](https://ojapos.web.app) · [Demo video](#) · [Devpost](#) · [Android APK](#) · MIT licence

Built for the **Dakar Bitcoin Hack 2026**.

---

## Why Oja POS

Market traders and POS agents move a huge share of everyday commerce in Nigeria, and the same is true in markets across Africa. Their tools are fragile: card machines are rented, bank transfers fail, cash is hard to count, and every extra payment method means another app or device.

Lightning is fast and cheap enough to fix part of this, but only if a trader never has to learn Bitcoin to use it. Oja POS hides the complexity. The trader types a naira amount on a keypad, the app works out the sats, and the customer scans a QR code.

## What it does

- **Lightning sales, priced in naira.** Type ₦2,500, get a Lightning invoice QR at the live BTC/NGN rate, and see "Payment received" only after the merchant's wallet confirms it.
- **Non-custodial by design.** The merchant connects their own wallet with Nostr Wallet Connect (NWC). Oja POS asks that wallet for invoices and never holds the sats. Disconnecting removes the connection.
- **Every other way to pay.** Card, bank transfer and USSD run through Paystack on the customer's own phone, and cash is recorded in one tap, so the day's total is the real total.
- **Bills from the same till.** Top up a naira float, then sell airtime, data, TV subscriptions and electricity tokens (via VTpass). Failed purchases are refunded automatically.
- **One codebase.** Flutter builds for Android, iOS and the web.

## How the Lightning flow works

1. The merchant pastes an NWC connection string from their wallet (for example Alby Hub or Coinos).
2. For each sale, the app sends an encrypted `make_invoice` request to the wallet over a Nostr relay.
3. The invoice is shown as a QR code. The customer pays from any Lightning wallet.
4. The app polls `lookup_invoice` and marks the sale paid only once the wallet reports it settled.

The Lightning client is written in **pure Dart**, so the same code runs on Android, iOS and the web. It implements:

- BIP-340 Schnorr signatures for signing Nostr events.
- NIP-44 v2 encryption (ECDH, HKDF, ChaCha20, HMAC-SHA256), preferred when the wallet supports it.
- NIP-04 encryption as a fallback, chosen from the wallet's info event.
- NIP-01 relay messaging over WebSocket.
- NIP-47 requests: `get_balance`, `make_invoice`, `lookup_invoice`.

The connection string is kept in the device's secure storage.

## Architecture

```mermaid
flowchart LR
    subgraph Client["Flutter app (Android / iOS / Web)"]
        UI["Charge, Bills, History"]
        NWC["Lightning client<br/>NIP-47 · pure Dart"]
    end

    UI -->|"Firebase ID token"| W["Cloudflare Worker"]
    UI <-->|"Read own data"| FS[("Firestore")]
    NWC <-->|"Encrypted Nostr messages"| LW["Merchant's Lightning wallet"]

    W -->|"Initialize / verify"| PS["Paystack"]
    PS -->|"Signed webhook"| W
    W -->|"Pay / requery"| VT["VTpass"]
    W -->|"Ledger writes"| FS
    W -->|"BTC / NGN rate"| CG["CoinGecko"]
```

Lightning payments go directly between the app and the merchant's wallet. Everything involving the naira float (card payments, top-ups and bills) is decided by the Worker.

### Payment flows

**Lightning.** The app talks to the merchant's wallet over NWC, as described above. Sats land in the merchant's wallet, not in the in-app float.

**Card, transfer and USSD (Paystack).** The Worker creates a transaction and records what the reference is for. The customer pays through the checkout link, shown as a QR code. The Worker verifies the payment with Paystack, checks the amount and currency against its own record, and credits the merchant's naira float once. A signed webhook confirms payments even if the app was closed.

**Bills (VTpass).** The Worker validates the request, takes the amount from the float and creates a pending transaction in one atomic write, then calls VTpass.
- Success is recorded.
- A definite failure is refunded.
- An unclear answer, including a network error, stays pending until a status check settles it.

## Security

- **No secrets in the app.** Paystack, VTpass and Firebase Admin credentials are Worker secrets.
- **Authenticated API.** Protected endpoints require a verified Firebase ID token.
- **The client cannot edit its float.** Only the Worker credits or debits `balanceKobo`. Firestore rules limit what clients can write, including recording cash and Lightning sales.
- **Credits happen once.** The transaction ID is the idempotency key, so a payment confirmed twice by the webhook and a manual verify is credited once.
- **No overdrafts.** Debits use an optimistic-concurrency precondition on the user document and retry, so two simultaneous purchases cannot overdraw the float.
- **Webhook verification.** Paystack webhooks are checked with HMAC-SHA512 and a timing-safe comparison, then re-verified with Paystack before crediting.
- **Server-side pricing.** Data and TV plan prices come from VTpass, never from the client.
- **Safe settlement.** Network errors alone never trigger a refund.

## Tech stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart (Android, iOS, web) |
| Auth and data | Firebase Authentication, Cloud Firestore |
| Backend | Cloudflare Workers (JavaScript) |
| Bitcoin payments | Lightning Network, Nostr Wallet Connect (NIP-47) |
| Card, transfer, USSD | Paystack |
| Airtime, data, TV, electricity | VTpass |
| Exchange rate | CoinGecko |
| Hosting | Firebase Hosting, Cloudflare Workers |

## Project structure

```text
oja_pos/
├── lib/
│   ├── services/
│   │   ├── nwc.dart        # Pure-Dart Lightning (NWC) client
│   │   ├── wallet.dart     # Wallet connection handling
│   │   ├── api.dart        # Worker API client
│   │   └── db.dart         # Firestore operations
│   ├── screens/            # Auth, home, charge, collect, bills, history, more
│   ├── widgets/
│   ├── models/
│   ├── config.dart
│   └── firebase_options.dart
├── worker/
│   ├── src/                # auth, firestore ledger, paystack, vtpass, routes
│   ├── test/
│   └── wrangler.toml
├── test/                   # Flutter tests
├── landing/                # Landing page and Flutter web build (/app/)
├── assets/  brand/  branding/
├── firestore.rules
├── firebase.json
├── setup.sh
└── build_web.sh
```

## Demo walkthrough

A three-minute path through the main flows, using test credentials:

1. **Create an account** with a business name.
2. **Connect a wallet.** Go to Account → Connect wallet and paste an NWC connection string.
3. **Take a Lightning payment.** Charge ₦1,500, choose Lightning, and pay the QR code from another Lightning wallet.
4. **Take a card payment.** Charge ₦2,000, choose Card / Transfer, and pay with Paystack test credentials.
5. **Sell airtime.** Go to Bills → Airtime, enter ₦500, choose MTN, and use the VTpass sandbox test number.

The dashboard and history update after each step.

## Getting started

### Requirements

- Flutter SDK 3.22 or later
- Node.js 20 or later
- A Firebase project
- A Cloudflare account
- Paystack and VTpass accounts (test or sandbox is fine)

### 1. Clone

```bash
git clone https://github.com/Gideonjon/oja_pos.git
cd oja_pos
```

### 2. Configure Firebase

1. Enable **Authentication → Sign-in method → Email/Password**.
2. Create a Cloud Firestore database and deploy the rules:
   ```bash
   firebase deploy --only firestore:rules
   ```
3. Register the Android, iOS and web apps, then generate `lib/firebase_options.dart`:
   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure --platforms=android,ios,web
   ```
4. Create a service account key under **Project settings → Service accounts**. Keep the JSON private and out of version control.

### 3. Deploy the Worker

```bash
cd worker
npm install
npm test
npx wrangler login
```

Set your Firebase project ID and allowed origins in `wrangler.toml`, then add the secrets:

```bash
npx wrangler secret put PAYSTACK_SECRET_KEY
npx wrangler secret put VTPASS_API_KEY
npx wrangler secret put VTPASS_PUBLIC_KEY
npx wrangler secret put VTPASS_SECRET_KEY
npx wrangler secret put FIREBASE_SERVICE_ACCOUNT   # paste the full JSON
npx wrangler deploy
```

Check it:

```bash
curl https://oja-pos-api.<your-subdomain>.workers.dev/health
# {"ok":true,"service":"oja-pos-api"}
```

### 4. Paystack webhook

In **Settings → API Keys & Webhooks**, set the webhook URL to:

```text
https://oja-pos-api.<your-subdomain>.workers.dev/paystack/webhook
```

Use test keys until you have completed your integration checks.

### 5. VTpass

The Worker starts on the VTpass sandbox (`https://sandbox.vtpass.com/api`). Switch endpoint and credentials for production.

### 6. Run the app

```bash
cd ..
flutter pub get
flutter run --dart-define=API_BASE_URL=https://oja-pos-api.<your-subdomain>.workers.dev
# or, for web:
flutter run -d chrome --dart-define=API_BASE_URL=https://oja-pos-api.<your-subdomain>.workers.dev
```

## Deployment

### Web (Firebase Hosting)

The landing page is served from `landing/`, with the Flutter web app under `/app/`.

```bash
flutter build web --release --base-href /app/ \
  --dart-define=API_BASE_URL=https://oja-pos-api.<your-subdomain>.workers.dev

rm -rf landing/app && mkdir -p landing/app
cp -R build/web/. landing/app/

firebase deploy --only hosting
```

Add your domain to **Firebase Authentication → Settings → Authorized domains**, and to the Worker's `ALLOWED_ORIGINS`.

### Android

```bash
flutter build apk --release --split-per-abi \
  --dart-define=API_BASE_URL=https://oja-pos-api.<your-subdomain>.workers.dev
```

Firebase Hosting's free plan doesn't accept APK uploads. Publish the APK as a **GitHub Release** (or on Cloudflare R2) and point the landing page's download buttons at it. The links live in the `LINKS` block at the bottom of `landing/index.html`.

## API reference

All endpoints except `/health`, `/rates` and the Paystack webhook need `Authorization: Bearer <Firebase ID token>`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/rates` | BTC/NGN rate (cached for 60 seconds) |
| POST | `/paystack/initialize` | Start a card, transfer or USSD payment |
| POST | `/paystack/verify` | Verify a payment and credit the float |
| POST | `/paystack/webhook` | Paystack webhook (signature checked) |
| GET | `/bills/variations?serviceID=` | Data and TV plans |
| POST | `/bills/verify-customer` | Check a meter or smartcard number |
| POST | `/bills/pay` | Buy airtime, data, TV or electricity |
| POST | `/bills/requery` | Resolve a pending bill |

## Known limitations

- **Lightning sales settle in the merchant's wallet, not the naira float.** There is no sats-to-naira conversion or cash-out inside the app yet.
- **Float withdrawal isn't implemented.** Paystack sales credit the in-app float, which can pay for bills but can't yet be withdrawn to a bank account.
- **Paystack fees aren't deducted** from the credited amount.
- **No NIP-42 relay authentication.** Wallets that require authenticated relays may not work.
- **Bills run on the VTpass sandbox.** Live accounts that require IP whitelisting may need a fixed outbound IP, which Workers don't provide by default.
- **Rate limiting** still needs to be configured on the Worker before production use.
- **Amounts** are whole naira, and Lightning amounts round up to the next satoshi.

## Roadmap

- Naira float withdrawal to bank accounts
- Deduct payment-provider fees when crediting the float
- NIP-42 relay authentication and verification of incoming Nostr event signatures
- Let customers pay for airtime and electricity directly in sats
- Signed Nostr receipts for each sale

## Troubleshooting

| Issue | What to try |
|---|---|
| Firebase is not configured | Run `flutterfire configure` from the repo root. |
| Android build fails on minSdk | Set the Android minimum SDK to 23 or higher. |
| Cannot reach the server | Check the `API_BASE_URL` passed with `--dart-define`. |
| Session expires on every API call | Make sure the Worker's Firebase project ID matches the app's. |
| Web sign-in fails after deploy | Add the site's domain to Firebase Authentication's authorized domains. |
| Wallet won't connect | Create an NWC connection that allows `make_invoice` and `lookup_invoice`. |
| Firebase Hosting rejects an APK | Host the APK on GitHub Releases or R2 instead. |

## License

[MIT](LICENSE)
