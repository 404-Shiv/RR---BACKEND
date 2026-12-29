# RupeeRadar — Supabase Backend Schema

PostgreSQL / Supabase backend schema powering **[RupeeRadar](https://github.com/404-Shiv/RupeeRadar)**, a privacy-first personal finance & net worth tracker for Indian investors.

## Tables

All tables live in the `public` schema with **Row Level Security (RLS)** enabled and scoped to `auth.uid()`:

| Table | Purpose |
| :--- | :--- |
| `users` | Extends `auth.users` with profile metadata, user type (`student`/`professional`/`adult`/`senior`), and monthly income |
| `assets` | User assets (category, quantity, purchase price, current value, currency) |
| `liabilities` | Loans/debts with lender, principal, outstanding balance, EMI, and interest rate |
| `goals` | Financial targets with linked asset UUIDs and tracking status |
| `income` | Income entries with source, category, date, and INR default currency |
| `expenses` | Expense entries by category and date |
| `snapshots` | Point-in-time net worth snapshots storing assets/liabilities JSON |
| `essentials` | Core financial-health checklist items (`good` / `review` / `not-set`) |

## Auth Trigger

- `public.handle_new_user()` (`plpgsql`, `security definer`) runs on `after insert on auth.users` via `on_auth_user_created` to create a matching row in `public.users`.

## Setup

1. Create a Supabase project.
2. Open the **SQL Editor** and run [`schema.sql`](./schema.sql).
3. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in RupeeRadar's local `.env`.
