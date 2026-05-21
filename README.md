# Lumiinous Glow — Luxury Jewelry Store

A complete Next.js e-commerce store for luxury jewelry with WhatsApp ordering, Firebase backend, Cloudinary image storage, and a full admin panel.

---

## 🗂️ Project Structure

```
lumiinous-glow/
├── app/
│   ├── (store)/                    ← Public store (route group)
│   │   ├── layout.tsx              ← Navbar + Footer wrapper
│   │   ├── page.tsx                ← Homepage
│   │   ├── product/[slug]/page.tsx ← Product detail page
│   │   └── category/[slug]/page.tsx← Category listing
│   ├── admin/                      ← Admin panel
│   │   ├── login/page.tsx          ← Admin login
│   │   ├── page.tsx                ← Dashboard
│   │   ├── products/               ← Product management
│   │   │   ├── page.tsx            ← Product list
│   │   │   ├── new/page.tsx        ← Add product
│   │   │   └── [id]/edit/page.tsx  ← Edit product
│   │   ├── categories/page.tsx     ← Category management
│   │   ├── orders/page.tsx         ← WhatsApp orders info
│   │   └── settings/page.tsx       ← Store settings
│   ├── api/                        ← API routes
│   │   ├── admin/auth/route.ts     ← Admin login API
│   │   ├── products/route.ts       ← GET all / POST product
│   │   ├── products/[id]/route.ts  ← GET/PUT/DELETE product
│   │   ├── categories/route.ts     ← Categories API
│   │   └── cloudinary/route.ts     ← Image upload API
│   ├── globals.css                 ← All styles + design tokens
│   └── layout.tsx                  ← Root layout
│
├── components/
│   ├── store/                      ← Storefront components
│   │   ├── Navbar.tsx              ← Logo + search + menu + WA icon
│   │   ├── AnnouncementBar.tsx     ← Scrolling top bar
│   │   ├── CategoryCircles.tsx     ← Round category icons (like screenshot)
│   │   ├── HeroBannerSlider.tsx    ← Auto-sliding hero banner
│   │   ├── ProductCard.tsx         ← Product card with WA button
│   │   ├── ProductSection.tsx      ← Horizontal scroll section
│   │   ├── TrustSection.tsx        ← Brand values grid
│   │   ├── ReviewsSection.tsx      ← Customer reviews
│   │   ├── Footer.tsx              ← Store footer
│   │   └── WhatsAppButton.tsx      ← Reusable WA order button
│   ├── product/                    ← Product detail components
│   │   ├── ImageGallery.tsx        ← Main image + thumbnails
│   │   ├── PriceDisplay.tsx        ← Price + discount + % off
│   │   ├── BadgeList.tsx           ← Feature icons + pill badges
│   │   ├── StockStatus.tsx         ← In stock / out of stock
│   │   ├── WhatsAppOrderButton.tsx ← Big green WA button
│   │   ├── ReviewsList.tsx         ← Reviews with star bars
│   │   └── RelatedProducts.tsx     ← You may also like
│   ├── admin/                      ← Admin components
│   │   ├── Sidebar.tsx             ← Admin navigation
│   │   ├── DashboardStats.tsx      ← Stats cards
│   │   ├── ProductForm.tsx         ← Add/Edit product form (4 tabs)
│   │   ├── BadgeToggles.tsx        ← 15 individual badge toggles
│   │   ├── ImageUploader.tsx       ← Drag & drop + Cloudinary
│   │   └── ProductTable.tsx        ← Product list table
│   └── ui/                         ← Reusable UI
│       ├── Button.tsx
│       ├── Input.tsx               ← Input + Textarea + Select
│       ├── Toggle.tsx              ← Toggle switch
│       ├── Accordion.tsx           ← Expandable sections
│       ├── Badge.tsx               ← Badge chips
│       ├── Modal.tsx               ← Modal + ConfirmModal
│       └── Spinner.tsx             ← Loading states + skeleton
│
├── lib/
│   ├── firebase/
│   │   ├── config.ts               ← Firebase init
│   │   ├── products.ts             ← All product CRUD operations
│   │   └── categories.ts           ← Category CRUD
│   ├── cloudinary/upload.ts        ← Upload/delete images
│   ├── whatsapp.ts                 ← Message generator + URL builder
│   ├── product-code.ts             ← Auto product code generator
│   └── utils.ts                    ← formatPrice, cn, slugify etc.
│
├── hooks/
│   ├── useProducts.ts              ← Fetch product lists
│   ├── useProduct.ts               ← Fetch single product
│   └── useCategories.ts            ← Fetch categories
│
├── types/index.ts                  ← All TypeScript types
├── constants/
│   ├── badges.ts                   ← 15 badge definitions
│   ├── categories.ts               ← Default store categories
│   └── whatsapp.ts                 ← Announcement messages
└── middleware.ts                   ← Admin auth protection
```

---

## ⚡ Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Set up environment variables
Create `.env.local` in root:
```env
# Firebase
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# Cloudinary
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# WhatsApp number (country code + number, no + or spaces)
NEXT_PUBLIC_WHATSAPP_NUMBER=919876543210

# Admin password
ADMIN_PASSWORD=your_secure_password
```

### 3. Run development server
```bash
npm run dev
```

### 4. Open in browser
- **Store:** http://localhost:3000
- **Admin:** http://localhost:3000/admin

---

## 🔥 Firebase Setup

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create a new project
3. Enable **Firestore Database** → Start in production mode
4. Go to Project Settings → Your Apps → Add Web App
5. Copy the config values to `.env.local`
6. In Firestore, set these rules for development:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
7. For production, tighten rules so only admin API can write.

---

## ☁️ Cloudinary Setup

1. Sign up at [cloudinary.com](https://cloudinary.com) (free tier is enough)
2. Dashboard → Settings → Access Keys
3. Copy **Cloud Name**, **API Key**, **API Secret** to `.env.local`

---

## 📱 WhatsApp Setup

1. Use your business WhatsApp number
2. Format: `91XXXXXXXXXX` (India: 91 + 10-digit number)
3. Add to `.env.local` as `NEXT_PUBLIC_WHATSAPP_NUMBER`

---

## ✏️ HOW TO MAKE YOUR OWN CHANGES

### Change Brand Name / Tagline
**File:** `components/store/Navbar.tsx`
```tsx
// Line ~40 — change these:
<div>Lumiinous Glow</div>
<div>Your Luxury Soulmate</div>
```
Also update: `app/layout.tsx` (metadata title/description)

---

### Change WhatsApp Number
**File:** `.env.local`
```env
NEXT_PUBLIC_WHATSAPP_NUMBER=919876543210
```

---

### Change WhatsApp Order Message
**File:** `lib/whatsapp.ts`
```ts
// Edit the generateWhatsAppMessage function
// Change the message template to whatever you want
```

---

### Change Announcement Bar Text
**File:** `constants/whatsapp.ts`
```ts
export const ANNOUNCEMENT_MESSAGES = [
  '✦ Your custom message here',
  '✦ Another message',
]
```

---

### Change Hero Banner Slides
**File:** `components/store/HeroBannerSlider.tsx`
```ts
const SLIDES = [
  {
    tag: 'New Collection 2025',
    title: 'Your Title\nHere',
    subtitle: 'Your subtitle text',
    ctaLabel: 'Shop Now',
    ctaHref: '/category/necklaces',
    bgGradient: 'from-[#FAF7F2] via-[#F0E8DC] to-[#E8D5B0]',
  },
  // Add more slides...
]
```

---

### Change Colors / Fonts
**File:** `app/globals.css` (CSS variables at top)
```css
:root {
  --cream: #FAF7F2;       /* Background color */
  --gold: #C9A96E;        /* Accent gold */
  --gold-dark: #9A7A4A;   /* Dark gold */
  --ink: #1A1410;         /* Dark text / buttons */
}
```
Also in: `tailwind.config.ts` under `theme.extend.colors`

---

### Add a New Category
**File:** `constants/categories.ts`
```ts
export const STORE_CATEGORIES = [
  // Add your new category:
  { id: 'anklets', slug: 'anklets', name: 'Anklets', emoji: '✨' },
]
```

---

### Add a New Badge
**File:** `constants/badges.ts` — add to `BADGE_DEFINITIONS` array
**File:** `types/index.ts` — add the key to `BadgeKey` type

---

### Change Trust Section Items
**File:** `components/store/TrustSection.tsx`
```ts
const TRUST_ITEMS = [
  { icon: '🛡️', title: 'Your Title', desc: 'Your description' },
]
```

---

### Change Admin Password
**File:** `.env.local`
```env
ADMIN_PASSWORD=yournewpassword
```

---

### Change Product Card Size
**File:** `components/store/ProductCard.tsx`
- Change `w-[160px]` and `h-[160px]` to your preferred dimensions

---

### Modify Product Detail Page Layout
**File:** `app/(store)/product/[slug]/page.tsx`
- Reorder sections, add/remove accordion items, change WhatsApp button style

---

## 🚀 Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel Dashboard
# Project → Settings → Environment Variables
# Add all variables from .env.local
```

---

## 📋 Admin Panel Guide

| URL | What it does |
|-----|-------------|
| `/admin` | Dashboard with product stats |
| `/admin/products` | List all products, search, delete |
| `/admin/products/new` | Add new product (4 tabs) |
| `/admin/products/[id]/edit` | Edit any product |
| `/admin/categories` | Manage categories |
| `/admin/orders` | WhatsApp order flow info |
| `/admin/settings` | Store configuration |

### Adding a Product
1. Go to `/admin/products/new`
2. **Basic Info tab:** Name, Category, Price, Stock, Images
3. **Content tab:** Description, Specifications, Jewelry Care, Warranty, Delivery
4. **Badges tab:** Toggle individual badges on/off (15 available)
5. **Reviews tab:** Set aggregate rating and review count
6. Click **Create Product**

---

## 🎨 Design System

| Token | Value | Use |
|-------|-------|-----|
| `cream` | #FAF7F2 | Page background |
| `gold` | #C9A96E | Primary accent |
| `ink` | #1A1410 | Dark text, buttons |
| `border` | #E8DDD0 | All borders |
| `font-serif` | Cormorant Garamond | Headings, logo |
| `font-sans` | Jost | Body text |
