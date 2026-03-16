# 🛍️ NEXUS STORE — SETUP GUIDE
## Firebase + WhatsApp + Vercel Deploy

---

## STEP 1 — Firebase Project Create Karanna

1. https://console.firebase.google.com hara gihilla **"Create a project"** click karanna
2. Project name danna (e.g. "my-store-db")
3. **Build → Realtime Database** hara gihilla **"Create Database"** click karanna
4. **"Start in test mode"** select karanna (development eka hatharata)
5. Location: **Asia Pacific** select karanna

---

## STEP 2 — Firebase Config Ganna

1. Firebase Console → **⚙️ Project Settings** hara yanna
2. **"Your apps"** section eke **"</> Web"** click karanna
3. App register karanna, dann **firebaseConfig** object eka copy karanna:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSy...",
    authDomain: "your-project.firebaseapp.com",
    databaseURL: "https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "your-project",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abcdef"
};
```

4. **index.html** file eke `firebaseConfig` object eka replace karanna

---

## STEP 3 — WhatsApp Number Set Karanna

`index.html` eke meka handanna:
```javascript
let SETTINGS = {
    storeName: "NEXUS",
    whatsapp: "+94XXXXXXXXX",   // ← Mata number eka denna (country code ekka)
    sellerKey: "1234",
    bankDetails: "..."
};
```

**Format:** `+94771234567` (Sri Lanka eka `+94`, then number eka)

---

## STEP 4 — Seller Key Change Karanna

Default key eka **"1234"**. Seller Dashboard → Settings eke change karanna puluwan.

---

## STEP 5 — Vercel Deploy Karanna

### Option A: GitHub haraha (Recommended)

```bash
# 1. GitHub account hadanna (github.com)
# 2. New repository create karanna
# 3. Files 2ek (index.html + vercel.json) upload karanna

# Then:
# 1. vercel.com hara gihilla signup karanna
# 2. "New Project" → GitHub repo select karanna
# 3. Deploy click karanna — Done! ✅
```

### Option B: Vercel CLI

```bash
# Node.js install karanna (nodejs.org)
npm install -g vercel
cd /your-folder/
vercel login
vercel --prod
```

---

## STEP 6 — Firebase Database Rules Set Karanna

Firebase Console → Realtime Database → Rules:

```json
{
  "rules": {
    "products": {
      ".read": true,
      ".write": true
    },
    "orders": {
      ".read": true,
      ".write": true
    },
    "settings": {
      ".read": true,
      ".write": true
    }
  }
}
```

> ⚠️ Production site eke seller authentication add karanna puluwan (Firebase Auth)

---

## HOW IT WORKS — Features

| Feature | Details |
|---------|---------|
| 🌑 Dark Theme | Black + neon green, animated grid bg |
| 👤 Customer View | Hero animations, product grid, buy modal |
| 🛒 Buy Flow | Name/Phone/Address form + Payment options |
| 💳 Payment | Card / Bank Transfer / Cash on Delivery |
| 📱 WhatsApp | Order place wuna gaman auto WhatsApp link open wena |
| 🔐 Seller Login | Key enter karala login wena (default: 1234) |
| 📦 Add Products | Name, Price, Description, Image, Stock |
| ✏️ Edit/Delete | Real-time update, stock management |
| 📊 Orders View | All orders real-time, WhatsApp contact button |
| ⚙️ Settings | Store name, WhatsApp number, seller key, bank details |
| 🔥 Firebase RT | Real-time sync - one tab update wunal danme penna |
| ✨ Animations | Floating particles, orbs, card hover effects |

---

## SELLER LOGIN

Website eke **top-right corner** eke **"🔐 SELLER"** button click karanna.
Default password: **1234**
(Settings eke change karanna puluwan)

---

## WHATSAPP MESSAGE FORMAT

Order place wunal seller WhatsApp ekata message eka denna:

```
🛍️ NEW ORDER — NEXUS

📦 Product: Premium Watch
🔢 Qty: 1
💰 Total: Rs. 5,000
💳 Payment: CARD

👤 Customer: Kamal Silva
📞 Phone: +94771234567
📍 Address: No. 10, Galle Road, Colombo 03

🆔 Order ID: #A1B2C3D4
```

---

## CUSTOMIZATION

- **Store name:** Settings tab eke change karanna
- **Colors:** CSS eke `--accent: #00ff88` change karanna
- **Font:** Google Fonts CDN link replace karanna
- **Hero text:** HTML eke `.t1`, `.t2` classes hadanna

---

*Made with ❤️ — Firebase + WhatsApp + Vercel*
