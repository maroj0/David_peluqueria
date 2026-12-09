# Project: Appointment Booking System (Salón de Belleza)

Stack: React/Vite/Tailwind (frontend) + Node.js/Express/Prisma/PostgreSQL (backend).

## Project Structure

```
backend/        Node.js API (Express + Prisma)
frontend/       React SPA (Vite + Tailwind)
docker-compose.yml   PostgreSQL for local dev
```

## Setup Commands

```bash
# 1. Start PostgreSQL
docker-compose up -d

# 2. Backend
cd backend && npm install
npx prisma generate
npx prisma db push    # Creates tables
npm run db:seed        # Seeds demo data (admin/admin123)
npm run dev

# 3. Frontend (separate terminal)
cd frontend && npm install && npm run dev
```

## Backend Entry Point
`backend/src/index.js` — Express app, mounts all routes and starts the reminder cron.

## Key Files
- `backend/src/prisma/schema.prisma` — DB schema (all models)
- `backend/src/routes/public.js` — Public client endpoints (slots, appointments, client identify)
- `backend/src/routes/admin.js` — Protected admin CRUD
- `backend/src/services/slotService.js` — Availability logic (do not modify without understanding the slot interval + duration logic)
- `backend/src/services/whatsappService.js` — Twilio integration
- `backend/src/services/mpService.js` — Mercado Pago integration
- `backend/src/jobs/reminderCron.js` — Daily reminder job (runs at 7:50am)

## Admin Credentials
Default seed: username `admin`, password `admin123`. Configured via `BusinessConfig` table + `admin_password_hash` field.

## Frontend Pages
- `/` — Home (service list + CTA)
- `/booking` — 5-step reservation wizard
- `/my-appointments` — Client appointment history (phone + email auth)
- `/admin/*` — Protected admin panel (login at `/admin/login`)

## Important Constraints
- **Phone is the unique client identifier** — `clients.phone` is unique, email can change
- **24h rule** — appointments cannot be rescheduled/cancelled within 24 hours of start (enforced in public.js)
- **Slots** — availability is computed from `BusinessConfig.slot_interval_minutes` + provider existing appointments
- **Webhook idempotency** — validated by `mp_payment_id` in `mpService.js` before processing
- **Token auth** — admin routes require `Authorization: Bearer <token>` header

## Env Files
- `backend/.env` — not committed, create from `.env.example`
- `frontend/.env` — not committed, create from `.env.example`