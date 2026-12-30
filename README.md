# GhostPay

Receive payments through a public `@handle` link without handing out your legal name, phone number, or bank/UPI details.

![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript 5.8](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase RLS](https://img.shields.io/badge/Supabase-Postgres_RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Demo Mode](https://img.shields.io/badge/Checkout-Simulated_Demo-F59E0B?style=flat-square)

**Live Demo:** [ghostpay-orpin.vercel.app](https://ghostpay-orpin.vercel.app)  
*Heads up: guest checkout currently runs in simulated mode (`demo_transactions`)—no real money moves.*

---

## Visual Preview

![GhostPay sign-in screen](assets/screenshots/auth-preview.png)

*Dark-mode sign-in screen (`/login`): supports signing in with either an email address or a public `@handle` while keeping payout details locked away in PostgreSQL.*

---

## What is this? (Explain it like I'm 12)

Normally, when someone sends you money over UPI, they instantly see your real full name, phone number, or personal payment ID—even if they're just a stranger buying something online. That's a lot of private info to hand out just to get paid.

GhostPay works like a **P.O. box for payments**. You pick a public `@handle` and share that link or QR code instead. Anyone paying you only ever sees your nickname, while your real legal name and payout ID stay locked inside a private vault in the database.

---

## How it works (Step-by-step)

```mermaid
flowchart LR
    A["Reserve @handle (public.profiles)"] --> B["Share /:handle Link or QR"]
    B --> C["Payer Opens Guest Checkout"]
    C --> D["Simulated Entry (demo_transactions)"]
    D --> E["Dashboard Updates via Realtime"]
    F["Private Identity & KYC (public.users / kyc_verifications)"] -.->|Owner-only RLS| E
    G["Cashfree Edge Functions (optional source)"] -.->|Future live checkout| F
```

1. **Claim a `@handle`** — Sign up and reserve a unique public alias (checked live against `public.profiles` with a 500ms debounce).
2. **Keep your real details private** — During onboarding, your legal name and payout UPI ID are saved separately in `public.users`, protected by PostgreSQL Row Level Security and column-level grants.
3. **Share your link or QR** — Hand out `/:handle` (also supports `/pay/:handle` and `/@:handle`) or generate a scannable QR card directly from the dashboard.
4. **Test the checkout flow** — Guests open your public link, see only your alias, and submit a **simulated** payment into `demo_transactions` (no real money moves).
5. **Track activity live** — Your dashboard listens to Supabase Realtime `postgres_changes` events and updates receipts, balances, and KYC status cleanly in one place.

---

## The Nerdy Details (For Developers)

### Verified Tech Stack
- **Frontend:** React 19.1, TypeScript 5.8, Vite 7, React Router 7, `lucide-react`, `qrcode.react`, `jsqr`, `html-to-image`, custom CSS design tokens (dark and light themes)
- **Backend & Database:** `@supabase/supabase-js` 2.57, PostgreSQL Row Level Security (13 SQL migrations in `supabase/migrations/`), Supabase Realtime, Supabase Edge Functions (`create-payment`, `payment-success`)
- **Hosting & Security Headers:** Vercel with strict Content Security Policy, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `HSTS`, and `Permissions-Policy` in `vercel.json`

### Architecture & Engineering Decisions
- **Split public vs. private identity:** `public.profiles` stores only public alias claims (`id`, `alias_handle`) for discovery, while `public.users` isolates `real_legal_name`, `real_upi_id`, `wallet_balance`, and `kyc_verified` behind owner-only RLS policies (`id = (select auth.uid())`) and explicit column-level `SELECT`/`UPDATE` grants.
- **Database-enforced security boundaries:** All 13 migrations under `supabase/migrations/` start with `revoke all ... from public, anon, authenticated` and grant only the exact columns and operations needed. `public.transactions` has zero client write grants—status transitions belong strictly to backend/service-role code.
- **Handle-based auth UX (`src/pages/AuthPage.tsx`):** Handles are normalized without the leading `@`. Signup runs a 500ms debounced availability lookup on `public.profiles`, and login supports either email or `@handle` via the `get_email_for_handle` RPC.
- **Live dashboard & client-side QR tools:** Subscribes to Supabase Realtime `postgres_changes` for incoming records (`src/pages/DashboardPage.tsx`), includes QR generation (`qrcode.react`), camera/image QR scanning (`jsqr`), shareable card export (`html-to-image`), and simulated wallet top-up/transfer/withdrawal flows backed by SQL RPC migrations.
- **KYC sync trigger (`20261101000000_kyc_verifications.sql`):** Inserts/updates to `public.kyc_verifications` (owner-only RLS) fire the `sync_user_kyc_status` trigger to flip `public.users.kyc_verified`.
- **Server-side Cashfree Edge Function source (`supabase/functions/`):** `payment-success/index.ts` verifies HMAC webhook signatures (`x-webhook-signature`) against the raw request body using `crypto.subtle.verify` and checks existing transaction status (`payout_successful` / `failed`) to guard against duplicate processing.

### Routes

| Route | Purpose |
| :--- | :--- |
| `/login` | Sign in with email or `@handle` |
| `/signup` | Create an account and reserve a `@handle` |
| `/onboarding` | Set up public alias and private settlement identity |
| `/dashboard` | Balance, activity ledger, QR tools, send/withdraw/top-up, and KYC modal |
| `/:handle` | Public guest payment page (also `/pay/:handle` and `/@:handle`) |
| `/payment/return` | Return handler for checkout redirects |
| `/payment/success` | Simulated payment receipt page |

### Honest Limitations
- **Simulated checkout only:** The active frontend writes to `demo_transactions` and does not call `create-payment` or move real money.
- **Free-tier Supabase sleep:** Hosted free-tier Supabase projects pause after inactivity; if the live app stays on the initial spinner, restore the project in the Supabase dashboard.
- **External RPC definition:** `AuthPage.tsx` calls the `get_email_for_handle` RPC for `@handle` login, so a fresh Supabase setup needs that SQL function added alongside the 13 migrations in `supabase/migrations/`.
- **Apply KYC migration for persistence:** Ensure `20261101000000_kyc_verifications.sql` is applied so KYC status persists across reloads.

---

## Run it yourself

```bash
# 1. Install dependencies
pnpm install

# 2. Copy the env template and add your public Supabase project values
#    (never put a service-role key in any VITE_* variable)
cp .env.example .env.local

# 3. Apply all 13 SQL migrations in supabase/migrations/ in chronological order
#    starting with 20261011000000_ghostpay_schema.sql

# 4. Run locally or build for production
pnpm dev
pnpm build
```

### `.env.example` Variables

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

### Optional: Cashfree Edge Functions
`supabase/functions/` contains the server-side `create-payment` and `payment-success` functions for future live/sandbox checkout:

```bash
cp supabase/functions/.env.example supabase/functions/.env
supabase functions deploy create-payment
supabase functions deploy payment-success
```

Keep all Cashfree and service-role credentials strictly inside Supabase Function secrets (never in `VITE_*` variables), set `CASHFREE_ENV=sandbox` while testing, and point `PAYMENT_SUCCESS_WEBHOOK` to `https://<project-ref>.supabase.co/functions/v1/payment-success`.

---

## What I learned / What's next

Building GhostPay showed me why hiding a field in React isn't privacy—real privacy has to live inside PostgreSQL with RLS, `revoke all`, column-level grants, and raw-body webhook signature checks. Next, I want to add the `get_email_for_handle` RPC directly into versioned migrations, write automated database policy tests, and wire full Cashfree sandbox reconciliation end to end.
