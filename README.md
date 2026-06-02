# LocaList — Local Marketplace
**INSY 4325-002 · Enterprise Systems Management · Spring 2026**

> A full-featured local marketplace single-page web application with role-based access control, cloud database support, and online hosting.

---

## Quick Start

**No installation required.** Open `localist.html` in any modern browser.

| Browser | Minimum Version |
|---------|----------------|
| Chrome  | 90+ |
| Firefox | 88+ |
| Safari  | 14+ |
| Edge    | 90+ |

---



---

## Option A — Run Locally (No Setup)

1. Download `localist.html` from the zip file
2. Double-click it — opens in your default browser
3. Click a demo account button to sign in
4. Data is stored in your browser's `localStorage` and persists across sessions

---

## Option B — Deploy Online (GitHub Pages) // CAN IGNORE

Makes the app accessible to anyone with a URL — no download needed.

1. Go to [github.com](https://github.com) and sign in (create a free account if needed)
2. Click **+** → **New repository** → name it `localist` → set to **Public** → **Create**
3. Click **uploading an existing file** → drag `localist.html` → rename it to `index.html` → **Commit changes**
4. Go to **Settings** → **Pages** → Branch: **main** → **Save**
5. Wait ~60 seconds → your URL is: `https://[your-username].github.io/localist`
6. Share the URL — anyone can access it in their browser

HERE IS THE URL -- https://alwxwvo.github.io/localist/



---

## Option C — Enable Cloud Database (Firebase Firestore //CAN IGNORE

Enables shared, persistent data across all users and devices. Without this, each browser has its own isolated data.

### Step 1: Create Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Sign in with a Google account
3. Click **Create a project** → name it `localist` → disable Google Analytics → **Create**
4. Left sidebar: **Build** → **Firestore Database** → **Create database** → **Start in test mode** → **Next** → **Enable**

### Step 2: Get Your Config

1. Click the **gear icon** (top left) → **Project settings**
2. Scroll to **Your apps** → click the **Web icon** (`</>`)
3. Register the app as `localist` → **Register app**
4. Copy the `firebaseConfig` object — it looks like this:

```javascript
const firebaseConfig = {
  apiKey:            "AIzaSy...",
  authDomain:        "localist-abc12.firebaseapp.com",
  projectId:         "localist-abc12",
  storageBucket:     "localist-abc12.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123"
};
```

### Step 3: Update the App //CAN IGNORE

1. Open `localist.html` in a text editor
2. Find the `firebaseConfig` section near the top of the file (search for `YOUR_API_KEY`)
3. Replace the placeholder values with your copied config values
4. Save the file

### Step 4: Deploy

1. Re-upload the updated file to GitHub Pages (drag and drop → commit)
2. Visit your GitHub Pages URL — the **blue cloud banner** confirms Firebase is connected

> **Note:** Firebase requires HTTPS. The app must be hosted on GitHub Pages (or similar) for Firebase to work — it will not connect when opened as a local `file://` URL.

---

## Features

## ONE THING TO NOTE: TEST ITEMS APPEARING ON THE MAIN PAGE ARE THERE AS PLACEHOLDERS in order to see actual product listings you need to create some

### Buyer
- Browse products with search, category filter, price range slider, location filter, and in-stock toggle
- Product detail modal with description, stock status, star ratings, and seller info
- Add to cart with stock quantity cap enforcement
- Wishlist (save products with heart button)
- Checkout with card info, shipping address, and billing address
- Promo/coupon code support at checkout
- Order tracking timeline (Processing → Shipped → Delivered)
- Order receipt modal grouped by seller ("Fulfilled by...")
- Request order cancellations (requires seller approval)
- Leave star ratings and written reviews on products
- Message sellers directly from product cards or storefronts

### Seller
- Create product listings with photo upload, emoji fallback, category, price, stock
- Edit or remove listings
- View public storefront (auto-generated)
- Orders Received tab — see all orders containing your products
- Approve or deny buyer cancellation requests (restores inventory on approval)
- Update order status: Processing → Shipped → Delivered
- Create coupon codes (% discount, optional minimum order, scoped to your products only)
- Sales analytics: revenue, units sold, bar chart, top products, inventory alerts

### Admin
- User management: view all users, change account type, suspend/unsuspend accounts
- Order management: view all orders, update any order status (with inventory restoration)
- Coupon management: view and delete all coupons platform-wide
- DB Inspector: live view of all data tables with PK/FK relationship highlighting

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3 (custom properties, Grid, Flexbox), Vanilla JavaScript ES6+ |
| Application Logic | JavaScript — role-based access control, business rules, state management |
| Database (local) | Browser `localStorage` — JSON key-value store |
| Database (cloud) | Google Firebase Firestore — NoSQL document database |
| Image Storage | FileReader API → Base64 encoding → stored in DB |
| Hosting | GitHub Pages (HTTPS, free, permanent URL) |
| Fonts | Google Fonts — Syne (headings), DM Sans (body) |
| No build step | Zero dependencies, no npm, no server — pure browser runtime |

---

## Data Model (8 Tables)

| Table | Primary Key | Foreign Keys |
|-------|-------------|--------------|
| users | userId | — |
| products | productId | sellerId → users |
| orders | orderId | buyerId → users |
| order_items | orderItemId | orderId → orders, productId → products |
| reviews | reviewId | productId → products, userId → users |
| messages | messageId | fromUser → users, toUser → users |
| coupons | couponId | sellerId → users |
| carts | cartItemId | userId → users, productId → products |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Page appears blank | Open DevTools (F12) → Console → check for errors. Ensure the file is opened from a local drive, not a network share. |
| Firebase not connecting | File must be on HTTPS (GitHub Pages). Check that `firebaseConfig` values are correct with no extra spaces or quotes. |
| Data not persisting locally | Data is browser-specific when using localStorage. Do not clear browser cache if you want to keep your data. |
| Demo accounts missing | Open DevTools → Application → Storage → Clear site data → reload. The seed function recreates all accounts. |
| Images not showing | Use images under 200KB. localStorage has a ~5MB total limit — large images will fail silently. |
| Coupon not applying | Coupons are scoped to the seller who created them. The cart must contain at least one item from that seller. |

---

## Known Limitations

- Firebase is in **test mode** — no security rules. Add Firestore rules before any real-world use.
- Images stored as Base64 are not space-efficient. A production system would use Firebase Storage.
- No real email/SMS notifications — all alerts are in-app toasts only.
- No real payment processing — card details are collected but not sent to a payment gateway.
- The `localStorage` fallback is browser-specific — data does not sync between devices without Firebase.

---

## Course Information

- **Course:** INSY 4325-002 — Enterprise Systems Management
- **Term:** Spring 2026
- **Project:** LocaList — Local Marketplace Single-Page Application
