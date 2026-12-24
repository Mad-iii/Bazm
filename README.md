# Bazm

> Event ticketing and stall booking: a public site where customers book, and an admin site where organisers approve payments and send tickets.

**Live:** https://bazm-customer.vercel.app

![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black) ![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Features

**Customers**
- Browse events, choose a ticket tier, or pick a stall on a visual map
- Hold a place for a limited time while paying, 20 minutes by default
- Pay by arranging it on WhatsApp, then follow the order status
- Join a waitlist when something is sold out

**Organisers and admins**
- Create events, ticket tiers and stall maps
- Review bookings one by one or up to 100 at a time
- Email QR tickets on approval
- Two roles: `master` manages everything, `organizer` sees only assigned events
- Audit log of who did what

## Architecture

```mermaid
flowchart LR
    C[Customer site<br/>bazm-customer] --> CA[Serverless API]
    A[Admin site<br/>bazm-admin] --> AA[Serverless API]
    CA --> DB[(Supabase Postgres<br/>with row level security)]
    AA --> DB
    A --> DB
    CA -. waitlist mail .-> E[Resend email]
    AA -- ticket with QR --> E
    CA -. payment message .-> W[WhatsApp]
    J[Daily cron] --> CA
```

## Life of a booking

```mermaid
stateDiagram-v2
    [*] --> pending: customer checks out
    pending --> payment_received: organiser confirms payment
    payment_received --> approved: ticket emailed
    pending --> approved: approved directly
    pending --> rejected
    payment_received --> rejected
    pending --> expired: hold runs out
```

Bookings are created inside database functions, so two people cannot take the last ticket or the same stall.

## Project structure

```
bazm-customer/        public site and its API (checkout, status, waitlist, cron)
bazm-admin/           organiser site and its API (reviews, user management)
*/supabase/migrations 001 schema, 002 functions, 003 row level security
```

## Getting started

1. Create a Supabase project and run the three migration files in order. Both apps carry the same database, so run them once.
2. In each app folder:

```bash
npm install
npm run dev
```

The `api/` routes are Vercel functions. Run `vercel dev` instead if you need them locally.

| Variable | Used for |
| --- | --- |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Browser access |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | API routes (server only) |
| `RESEND_API_KEY`, `MAIL_FROM` | Emails |
| `APP_URL` | Links in messages |
| `CRON_SECRET` | Protects the job that releases expired holds |
| `HOLD_MINUTES`, `DEFAULT_WHATSAPP`, `TURNSTILE_SECRET` | Optional settings |
| `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID` | Optional automatic WhatsApp messages |

Deploy each folder as its own Vercel project.

## License

MIT. See [LICENSE](LICENSE).
