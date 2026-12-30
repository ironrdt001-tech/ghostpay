# GhostPay

Receive payments through a public `@handle` link without exposing your legal name, phone number, or bank details.

Live demo: [ghostpay-orpin.vercel.app](https://ghostpay-orpin.vercel.app)  
*Note: Guest checkout currently runs in simulated mode (`demo_transactions`). No real money moves.*

![GhostPay sign-in screen](assets/screenshots/auth-preview.png)

## Why GhostPay

Standard UPI links expose a recipient's legal name, linked phone number, or personal UPI ID to anyone who pays them. That makes accepting payments from clients, strangers, or online buyers unnecessarily revealing. GhostPay separates public discovery from private payout identity: payers only interact with a `@handle`, while sensitive account details stay isolated inside PostgreSQL behind Row Level Security and column-level grants.

## Architecture

```mermaid
flowchart LR
  Client["React 19 + Vite Client"] --> Auth["Supabase Auth & Handle RPC"]
  Client --> Profiles["public.profiles (public read)"]
  Client --> Users["public.users (owner-only RLS)"]
  Client --> Ledger["demo_transactions / transactions (Realtime)"]
  Client --> KYC["kyc_verifications"]
  KYC -->|trigger| Users
  Edge["Supabase Edge Functions (Cashfree source)"] -.->|future live checkout| Users
```

### Database Tables

| Table | Visibility | Purpose |
| :--- | :--- | :--- |
| `public.profiles` | Public read (`id`, `alias_handle`, `avatar_url`) | Public handle discovery and payment-link lookups |
| `public.users` | Owner only (`id = auth.uid()`) | Private `real_legal_name`, `real_upi_id`, `wallet_balance`, and `kyc_verified` |
| `public.demo_transactions` | Public insert (constrained), owner read | Simulated checkout records used by the active frontend demo |
| `public.transactions` | Restricted by RLS | Production ledger schema for escrow and payout states |
| `public.kyc_verifications` | Owner only (`user_id = auth.uid()`) | Legal name and PAN verification records synced via trigger |

### Routes

| Route | Purpose |
| :--- | :--- |
| `/login` | Sign in with email or `@handle` |
| `/signup` | Create an account and reserve a `@handle` |
| `/onboarding` | Set up public alias and private settlement identity |
| `/dashboard` | Balance, activity ledger, QR tools, send/withdraw/top-up, and KYC modal |
| `/:handle` | Public guest payment page (also supports `/pay/:handle` and `/@:handle`) |
| `/payment/return` | Return handler for checkout redirects |
| `/payment/success` | Simulated payment receipt with browser print-to-PDF support |

## Implementation Highlights

- **Frontend:** React 19, TypeScript 5.8, Vite 7, React Router 7, `lucide-react`, `qrcode.react`, `jsqr`, `html-to-image`, custom CSS design tokens (dark and light themes), hosted on Vercel.
- **Database-enforced privacy:** The browser ships only the public Supabase anon key. Access boundaries live in `supabase/migrations/`: anonymous visitors can read aliases from `public.profiles`, while `public.users` restricts private banking columns using Row Level Security and explicit column-level `SELECT`/`UPDATE` grants.
- **Handle authentication and validation:** Handles are stored without the leading `@`. Signup performs a 500ms debounced uniqueness check against `public.profiles`, and login accepts either email or `@handle` (resolved server-side via the `get_email_for_handle` RPC).
- **Dashboard and verification:** Fetches profile, ledger transactions, and KYC status independently, subscribes to Supabase Realtime `postgres_changes` events for live inserts, groups activity by IST date, and provides client-side QR generation and scanning. Submitting PAN details in the KYC modal upserts into `kyc_verifications` and fires the `sync_user_kyc_status` trigger to update `public.users.kyc_verified`.
- **Deployment headers:** `vercel.json` sets a restrictive Content Security Policy and standard browser security headers.

## Local Setup

1. Install dependencies:

   ```bash
   pnpm install
   ```

2. Copy `.env.example` to `.env.local` and configure your Supabase project values (never put a service-role key in any `VITE_` variable):

   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
   ```

3. Apply the SQL migrations in `supabase/migrations/` in chronological order in your Supabase SQL Editor, starting with `20261011000000_ghostpay_schema.sql`.

4. Run locally or build for production:

   ```bash
   pnpm dev
   pnpm build
   ```

### Optional Edge Functions

The `supabase/functions/` directory contains Cashfree Payment Gateway and Payouts integration source (`create-payment` and `payment-success`). For local development or deployment:

```bash
cp supabase/functions/.env.example supabase/functions/.env
supabase functions deploy create-payment
supabase functions deploy payment-success
```

Configure the same keys as Supabase Function secrets, keep all Cashfree and service-role credentials server-side, set `CASHFREE_ENV=sandbox` while testing, and point `PAYMENT_SUCCESS_WEBHOOK` to `https://<project-ref>.supabase.co/functions/v1/payment-success`.

## Scope & Limitations

- The active frontend checkout inserts `simulated` records into `demo_transactions` and does not call `create-payment` or move real money.
- `payment-success` verifies Cashfree webhook signatures against the raw request body, validates order ID/amount/currency, moves transactions to `escrowed`, and only marks `payout_successful` once Cashfree reports `SUCCESS` (leaving `RECEIVED`/pending transfers as `escrowed` for retry reconciliation).
- Free-tier Supabase projects pause after inactivity; if the live app hangs on the initial loading spinner, restore the project in the Supabase dashboard.
- Apply `supabase/migrations/20261101000000_kyc_verifications.sql` for persistent KYC records across reloads.
