# Salon Appointment Booking System

Stack: React/Vite/Tailwind (frontend) + Node.js/Express/Prisma/PostgreSQL (backend).

## Quick Start

```bash
# 1. Start PostgreSQL
docker-compose up -d

# 2. Backend
cd backend && npm install
npx prisma generate
npx prisma db push
npm run db:seed
npm run dev

# 3. Frontend (separate terminal)
cd frontend && npm install && npm run dev
```

## Project Structure

```
backend/        Node.js API (Express + Prisma)
frontend/       React SPA (Vite + Tailwind)
docker-compose.yml   PostgreSQL for local dev
```

## Tech Stack

- **Frontend**: React 18, Vite, TailwindCSS, React Router v6
- **Backend**: Node.js, Express, Prisma ORM
- **Database**: PostgreSQL 16
- **Auth**: JWT (admin), phone identifier (clients)
- **Integrations**: Mercado Pago (payments), Twilio WhatsApp (notifications)

## Default Admin Credentials

- Username: `admin`
- Password: `admin123`

## Environment Variables

Copy `.env.example` to `.env` in each directory and fill in the values.

## Key Files

- `backend/src/index.js` — Express entry point + route mounting
- `backend/src/prisma/schema.prisma` — Database schema
- `backend/src/routes/public.js` — Public API (slots, appointments, client identify)
- `backend/src/routes/admin.js` — Protected admin CRUD
- `backend/src/services/slotService.js` — Availability logic
- `backend/src/services/mpService.js` — Mercado Pago integration
- `backend/src/services/whatsappService.js` — Twilio WhatsApp integration
