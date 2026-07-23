# 🚌 SwiftBus™ — Full-Stack Web Bus Reservation System

A complete, production-quality **Bus Reservation System** built with:
- **Backend** — Node.js + Express REST API
- **Frontend** — Single-Page Application (Pure HTML/CSS/JS, no framework)
- **Database** — JSON flat-file persistence (zero setup, no DB install needed)
- **Auth** — JWT tokens + bcrypt password hashing
- **Payments** — Simulated OTP gateway (Card / UPI / Net Banking / Wallet)

---

## 🚀 Quick Start

### Requirements
- Node.js v16 or higher (`node --version` to check)

### Run
```bash
# 1. Install dependencies
npm install

# 2. Start the server
npm start

# 3. Open in browser
http://localhost:3000
```

### Demo Credentials
| Role      | Email                  | Password   |
|-----------|------------------------|------------|
| **Admin** | admin@swiftbus.com     | admin123   |
| Passenger | Register on the site   | Your choice|

---

## 📁 Project Structure

```
swiftbus-web/
├── server.js              ← Express server + all API routes
├── package.json
├── public/
│   └── index.html         ← Complete SPA (HTML + CSS + JS)
└── data/                  ← Auto-created on first run
    ├── users.json
    ├── buses.json
    ├── routes.json
    ├── bookings.json
    ├── waitlist.json
    ├── feedback.json
    └── notifications.json
```

---

## ✨ Features

### Passenger
| Feature | Description |
|---------|-------------|
| 🔐 Auth | Register, login with JWT, update profile |
| 🔍 Search | Search routes by city + date, browse all |
| 💺 Seat Map | Visual real-time seat grid (available / selected / booked) |
| 🎫 Book | Multi-step wizard: Seats → Passenger → Payment → Confirm |
| 💳 Payment | Simulated Card, UPI, Net Banking, Wallet with OTP flow |
| 📄 E-Ticket | Styled ticket viewer + print support |
| ❌ Cancel | Cancel with 85% refund simulation |
| ⏳ Waitlist | Join waitlist when bus is full; auto-notified on cancellation |
| ⭐ Feedback | Rate completed trips 1–5 stars with comments |
| 🔍 Reviews | View route reviews before booking |
| 🔔 Notifications | In-app bell + profile notification log |

### Admin
| Feature | Description |
|---------|-------------|
| 📊 Dashboard | Revenue, booking counts, avg rating, per-route revenue |
| 🗺️ Routes | Add / delete routes with full validation |
| 🚌 Buses | Add / delete buses (name, type, seat count) |
| 🎫 Bookings | View all bookings; cancel any booking |
| 👥 Users | View all registered users |
| ⏳ Waitlist | See all pending waitlist entries |
| ⭐ Reviews | Route-level feedback summary ranked by rating |
| 📈 Occupancy | Date-based occupancy report with progress bars |
| 📥 CSV Export | Download Bookings / Revenue / Users as CSV |

---

## 🔌 API Reference

### Auth
```
POST /api/auth/register      Register new passenger
POST /api/auth/login         Login → JWT token
GET  /api/auth/me            Get current user (auth)
PUT  /api/auth/profile       Update profile (auth)
```

### Routes & Buses
```
GET    /api/routes           List routes (optional ?from=&to=)
POST   /api/routes           Add route (admin)
DELETE /api/routes/:id       Delete route (admin)
GET    /api/routes/:id/seats Get seat availability (?date=YYYY-MM-DD)
GET    /api/buses            List all buses
POST   /api/buses            Add bus (admin)
DELETE /api/buses/:id        Delete bus (admin)
```

### Bookings
```
POST /api/bookings           Create booking (auth)
GET  /api/bookings/my        My bookings (auth)
GET  /api/bookings           All bookings (admin)
PUT  /api/bookings/:id/cancel Cancel booking (auth/admin)
```

### Waitlist
```
POST   /api/waitlist         Join waitlist (auth)
GET    /api/waitlist/my      My waitlist entries (auth)
DELETE /api/waitlist/:id     Leave waitlist (auth)
GET    /api/admin/waitlist   All waitlist entries (admin)
```

### Feedback
```
POST /api/feedback               Submit review (auth)
GET  /api/feedback/route/:id     Get route reviews (public)
GET  /api/feedback/all           All feedback summary (admin)
```

### Notifications
```
GET  /api/notifications          My notifications (auth)
POST /api/notifications/mark-read Mark all read (auth)
```

### Admin
```
GET /api/admin/stats          Dashboard statistics
GET /api/admin/users          All users
GET /api/admin/occupancy      Occupancy by date (?date=)
GET /api/admin/export/bookings  CSV export
GET /api/admin/export/revenue   CSV export
GET /api/admin/export/users     CSV export
```

---

## 🏙️ Pre-Seeded Routes

| ID   | From       | To          | Dep   | Fare  |
|------|------------|-------------|-------|-------|
| R001 | Bengaluru  | Mumbai      | 07:00 | ₹850  |
| R002 | Bengaluru  | Chennai     | 22:00 | ₹400  |
| R003 | Mumbai     | Pune        | 08:00 | ₹250  |
| R004 | Delhi      | Agra        | 06:00 | ₹350  |
| R005 | Bengaluru  | Hyderabad   | 18:00 | ₹600  |
| R006 | Chennai    | Coimbatore  | 21:00 | ₹380  |
| R007 | Delhi      | Mumbai      | 09:00 | ₹1200 |
| R008 | Hyderabad  | Bengaluru   | 20:00 | ₹580  |

---

## 💳 Payment Simulation

| Method       | How to "succeed" in demo          |
|--------------|-----------------------------------|
| Card         | Enter any card details + any 6-digit OTP |
| UPI          | Enter any UPI ID (must have @)    |
| Net Banking  | Select bank + enter any credentials |
| Wallet       | Select wallet                     |

All OTP prompts accept **any 6 digits** in demo mode.  
Auto-submits when all 6 digits are filled.

---

## 🔒 Security Features

- Passwords hashed with **bcrypt** (salt rounds: 10)
- Session tokens signed with **JWT** (24h expiry)
- Admin endpoints protected by role middleware
- Users can only access their own bookings/waitlist
- Input validation on all form fields (email, phone, date, fare)

---

## 🧩 Extending for Production

| Feature | How |
|---------|-----|
| Real database | Replace `read()`/`write()` in `server.js` with MySQL/PostgreSQL/MongoDB calls |
| Real payments | Integrate Razorpay / Stripe SDK in place of `POST /api/bookings` |
| Real SMS | Add Twilio / MSG91 in the cancellation/booking flow |
| Real email | Add Nodemailer / SendGrid after booking creation |
| Session refresh | Add `POST /api/auth/refresh` with refresh token |
| Image uploads | Use `multer` for bus photos |
| Deploy | Push to Railway / Render / Heroku with `npm start` |

---

## 🖼️ Pages

| Page | Route | Access |
|------|-------|--------|
| Home + Search | `/` | Public |
| Search Results | `/` (SPA state) | Public |
| Book Ticket Wizard | Modal | Login required |
| My Bookings | (SPA state) | Login required |
| Profile | (SPA state) | Login required |
| Admin Dashboard | (SPA state) | Admin only |
| Login / Register | (SPA state) | Guest only |

---

*SwiftBus™ — Converted from Java console app to full-stack web system.*
*Built for VTU CSE Software Engineering coursework.*
