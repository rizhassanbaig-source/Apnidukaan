# 🏪 ApniDukaan (V16.4) — Cloud QR Storefront & Direct WhatsApp Ordering

**Live Website:** [https://apnidukanpk-omega.vercel.app](https://apnidukanpk-omega.vercel.app)

**ApniDukaan** ek lightweight, mobile-first digital storefront aur QR ordering platform hai jo local dukandaaron (grocery, pharmacy, footwear, school bags, general stores) ko un ki apni online dukaan aur QR code deta hai. Customers counter par laga QR code scan kar ke dukaan ka page save kar sakte hain aur ghar baithe seedha **WhatsApp** par order bhej sakte hain.

---

## ✨ Key Features

- **📷 Direct QR Code & Shop Link (`?shop=ID`):** Har dukaan ka apna auto-generated QR code aur direct link hota hai, saath hi main page par built-in QR scanner bhi maujood hai.
- **🔒 Vendor Password / PIN Privacy:** Har dukandaar apni dukaan ke management panel ko apne password/PIN se lock rakhta hai taake koi doosra kisi aur ki dukaan na khol sake.
- **🛍️ Product Units & Photos:** Products ke saath custom units (`mg`, `ml`, `1 kg`, `500 gram`, `1 Piece`, `1 Pack / Box`) aur compressed product images add karne ki sahulat.
- **📲 Structured WhatsApp Order Receipts:** Customer ka naam, phone, address, items detail, total bill, aur payment status (`Cash on Delivery` ya `Online Paid`) formatted receipt ke saath seedha dukandaar ke WhatsApp par jata hai.
- **💳 Tiered Subscription & Admin Approval:** Transparent fee calculation (**Rs 500 base + har 50 products par Rs 200 add-on**) aur Transaction ID (TID) verification workflow.
- **☁️ Real-Time Cloud Sync & PWA Ready:** Single-file architecture (`HTML/CSS/JS`) jo **Firebase Realtime Database** aur **Vercel** par chalti hai.

---

## 🛠️ Tech Stack

- **Frontend:** Single-file HTML5, CSS3, Vanilla JavaScript (Emerald / Forest Green UI)
- **Database:** Firebase Realtime Database
- **QR Generation & Scanning:** QR API + Browser `BarcodeDetector` / Camera API
- **Hosting:** Vercel

---

## 🚀 Live Demo

👉 **Open ApniDukaan:** [https://apnidukanpk-omega.vercel.app](https://apnidukanpk-omega.vercel.app)
