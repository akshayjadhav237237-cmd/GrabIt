# GrabIt 📦✨
> **“Why own it when you can rent it?”** Rent gear from people nearby.

Say you need a camera for a weekend shoot. With GrabIt, you can find one nearby, check the dates and book it. You can also list gear of your own, from drones and power tools to speakers and camping equipment.

---

## 🌟 Key Features

- **Colours**: I used forest green (`#1F4D3A`), cream (`#FAF6EE`) and terracotta (`#D97D3F`) throughout the app.
- **Featured listings**: Each story runs for four seconds. Swipe to reset the timer or tap to open the listing.
- **Browse**: Search the two-column grid or narrow it down by category and price.
- **Voice search**: Speak a query using the Web Speech API or tap an example. A waveform shows when the mic is listening.
- **Dates**: Pick a rental period on the calendar. You can’t select booked or blocked dates.
- **Booking**: The app checks for overlapping rentals before confirming.
- **Dual Payment Methods**:
  - **Grabit Wallet**: Instant 1-swipe checkout with dynamic balance verification (₹20,000 balance).
  - **Razorpay**: Cards, UPI, and NetBanking checkout.
- **Slide to book**: The PanResponder slider snaps back if you let go too early.
- **Receipts**: Check pickup dates, charges in INR and your booking reference. You can copy the ID or manage the booking from here.
- **Messages**: Chat with the owner, follow booking updates and choose which notifications you get.
- **Disputes**: Report a user or listing, flag a booking or check the late cancellation policy.
- **Owner tools**: Edit, archive or delete listings after checking bookings. Track earnings and pending payouts in My Listings.

---

## 🏗️ Architecture & Tech Stack

### Frontend (`grabit-app`)
- **React Native / Expo** (Expo SDK 51, TypeScript)
- **React Navigation v6** (Bottom Tabs & Native Stack)
- **Theme Design System** (`src/theme/theme.ts`)
- **Custom Vector Icon Set** (Stroke-based SVGs)
- **Dynamic Image Resolver** (`src/utils/imageUrl.ts`)
- **Currency Formatter** (`src/utils/currency.ts` with `en-IN` INR `₹` formatting)

### Backend (`grabit-backend`)
- **Node.js & Express**
- **MongoDB & Mongoose ODM**
- **Firebase Auth** (Token sync & verification)
- **Razorpay Payments**
- **Expo Server SDK** (Push notifications)
- **AWS S3 / Local Static Serving** (Disk mock storage fallback)

---

## 🚀 Quick Start

### 1. Backend Setup
```bash
cd grabit-backend
npm install
npm run seed     # Seeds 12 realistic Indian listings with authentic Unsplash photos
npm start        # Starts backend server on port 5000
```

### 2. Frontend Setup
```bash
cd grabit-app
npm install
npm start        # Launches Expo Dev Server
npm run web      # Opens Web browser build
```

---

## 🧪 Verification & Test Suites

### Frontend
```bash
cd grabit-app
npm run typecheck                                   # TypeScript compiler check (0 errors)
node verify_carousel_seed_inr_wallet_flow.js        # Carousel, Seed, INR, Wallet & Receipt verification
node verify_module6_calendar_picker.js              # Calendar Range Picker 3-state machine
node verify_home_search_instant_booking.js          # Home feed & 2-column search grid
node verify_modules_1_to_5.js                       # Reviews, Verification, Search, Profile, Availability
node verify_payments_chat.js                        # Payments & Realtime Chat
node verify_wishlist.js                             # Wishlist & Heart Toggles
```

### Backend
```bash
cd grabit-backend
node test_payments.js                               # Razorpay & Wallet payment verification
node test_bookings.js                               # Booking lifecycle & double-booking guards
node test_wishlist.js                               # Wishlist routing & CRUD
node test_10_backlog_modules.js                     # Backlog integration suites
```

---

## 📄 License
MIT © GrabIt
