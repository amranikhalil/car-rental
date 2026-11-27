# Airsline — Airport Car Rental Platform

Full-stack web app for booking a rental car **before landing** at an Algerian airport.

Members of the Algerian diaspora flying home usually have no reliable way to reserve a car from abroad: they arrive, search on the spot, and get no guarantee on availability or price. Airsline lets them search cars by airport and dates, book in advance with a fixed total price, and lets the rental company manage its fleet and bookings from an admin panel.

## Features

**Customers**
- Search available cars by airport, pick-up date and return date
- Real-time availability: cars already booked on overlapping dates are excluded
- Car detail page (model, price per day, photos, transmission, fuel, options)
- Booking with protection option (basic / none) and automatic total price
  (`days × daily rate + protection`)

**Admin panel** (JWT-protected)
- Dashboard with booking and fleet stats
- Fleet management: create, edit and delete cars, with photo upload to Cloudinary
- Reservation management through the full lifecycle:
  `PENDING → CONFIRMED → RETURNED` (or `CANCELLED`)
- Double-booking prevention enforced server-side

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui, React Router, TanStack Query, Zustand, Axios |
| Backend | Node.js, Express 5, TypeScript, Zod validation, JWT auth, bcrypt |
| Database | PostgreSQL with Prisma ORM (migrations + seed) |
| Media | Cloudinary |
| Hosting / CI | Vercel (frontend), Render (backend), GitHub Actions |

## Architecture

```
car-rental/
├── frontend/          React + Vite SPA
│   └── src/
│       ├── api/       Axios client + API calls (cars, reservations, stats)
│       ├── pages/     Home, search, car detail, login, admin pages
│       ├── components/ Shared UI (search bar, photo uploader, shadcn/ui)
│       └── store/     Auth state (Zustand)
├── backend/           Express REST API
│   ├── src/
│   │   ├── routes/      HTTP routes
│   │   ├── controllers/ Business logic
│   │   ├── schemas/     Zod request validation
│   │   └── middleware/  JWT auth guard
│   └── prisma/        Schema, migrations, seed data
└── docs/              Feature notes
```

## API overview

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/login` | – | Log in, returns a JWT |
| GET | `/api/airports` | – | List covered airports |
| GET | `/api/cars` | – | List / search available cars |
| GET | `/api/cars/:id` | – | Car details |
| POST | `/api/cars` | Admin | Add a car |
| PUT | `/api/cars/:id` | Admin | Update a car |
| DELETE | `/api/cars/:id` | Admin | Delete a car |
| POST | `/api/reservations` | – | Create a booking |
| GET | `/api/reservations` | Admin | List bookings |
| GET | `/api/reservations/:id` | Admin | Booking details |
| PATCH | `/api/reservations/:id/status` | Admin | Change booking status |
| DELETE | `/api/reservations/:id` | Admin | Delete a booking |
| GET | `/api/stats` | Admin | Dashboard statistics |
| GET | `/health` | – | Health check |

## Getting started

**Prerequisites:** Node.js 20+, PostgreSQL

```bash
git clone https://github.com/amranikhalil/car-rental.git
cd car-rental
npm run install-all
```

Create `backend/.env`:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/airsline
JWT_SECRET=your-secret
PORT=3000
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=your-preset
```

Set up the database and run both apps:

```bash
cd backend
npx prisma migrate dev
npm run seed
cd ..
npm run dev        # starts API and web app together
```

The seed script creates the airports, sample cars and an admin account.

## Roadmap

- Online payment
- Email / SMS notifications on booking creation and confirmation
- Customer accounts and booking history

## Author

**Amrani Khalil**: full-stack developer · [GitHub](https://github.com/amranikhalil)
