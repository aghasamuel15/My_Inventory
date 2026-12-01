# SME Tracker

A Nigerian SME finance tracker for recording sales, expenses, customer debt, invoices, and profit reports using Next.js and Supabase.

## Features
- Record daily sales
- Track products, stock levels, restocks, removals, and low-stock alerts
- Show prioritized reorder alerts and suggested restock quantities
- Record whether sales and expenses affect cash or bank balances
- Automatically carry forward cash and bank opening balances, reconcile against counted/statement closing balances, and review per-account transaction details
- Add, edit, and review cashbook adjustments for missing receipts or payments; matching reconciliations update automatically
- Automatically deduct inventory when a product sale is recorded
- Record expenses
- Track customers who owe money
- Create and manage invoices
- Draft quotes and convert approved quotes into invoices
- Collect invoice payments online through Paystack
- Send payment receipts and print customer statements
- Share payment links by WhatsApp
- Create recurring schedules that generate reviewable invoice drafts
- Add a business name and logo to invoice PDFs
- Import bank-statement CSVs, text-based PDFs, or XLSX workbooks, map their columns, review suggested matches, and add unmatched entries to Cashbook without duplicating recorded transactions
- Review accrual-basis profit and loss, balance sheet, cash movement, chart of accounts, and journal entries
- Share business data with invited team members using Owner, Manager, Staff, and Viewer roles
- Compare daily, weekly, monthly, and yearly sales, expenses, and profit
- Rank top customers and best-selling products; review tracked product margins
- Export report CSVs
- Paid-access entitlement flow prepared for activation after testing
- Save sales and expenses offline and sync them when online
- Attach private receipt photos to expense records
- Send invoice payment reminders through WhatsApp
- See 30-day cash-flow forecasts and suggested stock reorders
- Review a weekly business health snapshot

## Local setup
1. Copy `.env.example` to `.env.local`.
2. Add your Supabase, Paystack, SMTP, and `CRON_SECRET` values.
3. Install dependencies:
   npm install
4. Run the app:
   npm run dev
5. Open http://localhost:3000

## Run with Docker
Build the production image with the public Supabase settings used by the browser bundle:

```sh
docker build \
  --build-arg NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co \
  --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key \
  -t sme-tracker .
```

Run it with the server-side settings from `.env.local`:

```sh
docker run --rm --env-file .env.local -p 3000:3000 sme-tracker
```

Open http://localhost:3000. The container runs the Next.js app; Supabase and other configured services remain external. `NEXT_PUBLIC_*` values are included in the browser bundle at build time, so rebuild the image if they change. Do not pass server secrets as build arguments or bake them into the image; provide them at runtime using the environment file.

## Tests and continuous integration
Run the unit tests with `npm test`. GitHub Actions runs the test suite and a production build on pushes to `main`, pull requests targeting `main`, and manual workflow dispatches. The build job uses placeholder public Supabase settings and does not require production credentials.

## App help assistant
The authenticated dashboard includes an AI assistant for questions about SME Tracker features. It cannot access or change business records. Responses use Vercel AI Gateway with `AI_GATEWAY_MODEL` (defaults to `recursive/flint-v1.0`) and fall back to `openai/gpt-4.1-mini` if the primary model fails. Vercel deployments use OIDC automatically; for local development, set `AI_GATEWAY_API_KEY` or pull a Vercel OIDC token with `vercel env pull`. Check current Gateway pricing and team billing before use.

## Supabase database
For a new project, run the entire `supabase/schema.sql`, then `supabase/invoice_workflow.sql`, `supabase/mobile_features.sql`, and `supabase/cashbook_reconciliation.sql` in the Supabase SQL Editor. Run `supabase/shared_businesses_bank_import.sql` after those, then `supabase/team_feature_permissions.sql`, `supabase/enforce_single_business_admin.sql`, and `supabase/accounting_ledger.sql`; these add shared-business roles, bank-statement import, configurable feature access, a single-Admin constraint, and the accrual accounting ledger. For an existing project, run any missing base migrations first, then the business migrations in that order. The accounting migration backfills existing sales, expenses, invoices, invoice payments, and cashbook adjustments into balanced journal entries; run it once after the other business migrations. The first account that creates a business becomes its Admin (stored as the `owner` role) and has full business, feature, and access-entitlement permissions. Invites and role changes are limited to Manager, Staff, and Viewer; Admin cannot be granted through an invite. Each invited account can belong to one business. Managers can manage the team; Staff can enter and edit business data; Viewer is read-only. The Admin can enable or disable Sales, Inventory, Expenses, Customers, Invoices, and Reports for each teammate role; role permissions still determine whether a teammate can write. The Admin's subscription covers invited teammates.

Team invitations are emailed using the configured `EMAIL_SMTP_HOST`, `EMAIL_SMTP_PORT`, `EMAIL_SMTP_USER`, `EMAIL_SMTP_PASS`, and `EMAIL_FROM` settings. Use a sender address verified by your SMTP provider; for best alignment, use the same address/domain as `EMAIL_SMTP_USER`. Set `NEXT_PUBLIC_SITE_URL` to the canonical HTTPS app URL so each invitation opens the `/invite` page with clear registration and sign-in actions. On Vercel, if this variable is missing or still contains a placeholder domain, invitation links fall back to `VERCEL_PROJECT_PRODUCTION_URL` and then `VERCEL_URL`; set the canonical URL explicitly for production so links never point to a preview deployment. A new teammate must register using the invited email address; an existing account can sign in with that address.

To improve inbox delivery, authenticate the sending domain with the DNS records required by your SMTP provider: publish its SPF and DKIM records, then configure DMARC (start with monitoring before enforcing a policy). Keep only one SPF record per domain and merge provider requirements into it. These settings must be made with your DNS/email provider; application code cannot force recipient mail systems to place messages in the inbox. Invitation emails use the `EMAIL_SMTP_*` settings above. Password-reset and account-confirmation emails are sent by Supabase Auth, so configure its custom SMTP sender separately in Supabase Authentication settings and allow the app callback URL in Redirect URLs.

Users can change their password from Settings or request a reset link from the sign-in or invitation page. Reset and signup links use `/auth/callback/complete` to exchange Supabase PKCE codes on the server, where the `@supabase/ssr` cookie adapter can access the verifier cookie. The `/auth/callback` page handles email OTP token hashes and browser-fragment sessions before opening the new-password form. Reset links stay on the origin where the request was started so the verifier cookie is available when the link is opened. Add `https://your-app-url/auth/callback/complete` and `https://your-app-url/auth/callback` (and the equivalent local development callback URLs when needed) to Supabase Authentication → URL Configuration → Redirect URLs. These reset options are available to Admins and invited Managers, Staff, and Viewers. Appearance preferences (Light, Dark, or System) are stored in the user's browser.

For email-confirmed signups, the same callback exchanges the one-time code and opens the dashboard.

**Paid-access migration order:** do not run `supabase/access_entitlements.sql` during testing. When enabling paid access, run it after the base migrations and then rerun `supabase/shared_businesses_bank_import.sql` so the business-aware entitlement checks and policies are restored. Do not run `access_entitlements.sql` after the shared-business migration, because it replaces business-aware access rules. In the SQL Editor, use Ctrl+A before Run; running only a selected excerpt will omit functions and policies defined later in the files. Existing sales and expenses are marked “unassigned” because their payment account was not previously recorded; invoice payments are mapped to cash or bank based on their payment method, while “other” payments remain unassigned. Assign unassigned transactions in Cashbook before reconciling those periods. Enter the initial opening balance for each account on its first reconciliation; later opening balances carry forward automatically from the prior saved actual closing balance. Reconciliations auto-save after all transactions have been assigned and an actual closing balance is entered.

If you hit the exact error `Could not find the 'address' column of 'customers' in the schema cache`, run the minimal repair script in `supabase/repair_missing_customer_address.sql` first, then rerun the full schema script if needed. This ensures the column exists and forces PostgREST to refresh its schema cache.

If adding a customer fails with `new row violates row-level security policy for table "customers"`, first confirm the shared-business and team feature migrations were run in order. Then run `supabase/repair_customer_rls.sql` in the SQL Editor. It restores the business-scoped customer trigger and role/entitlement/feature-aware RLS policies.

Admins should always have access to business data, even when subscription entitlements are enabled. If an Admin is blocked from adding customers or using another business feature, run `supabase/repair_admin_access.sql` in the SQL Editor to restore the Admin bypass in `has_active_access()`. Other roles still need active business access and their feature must be enabled.

The script requests a PostgREST schema-cache refresh. If Supabase still reports a missing function immediately afterward, run `NOTIFY pgrst, 'reload schema';` in the SQL Editor and retry. The app blocks writes without a valid authenticated session.

If Team access reports a missing `public.get_business_role_features` function, run the full `supabase/repair_business_role_feature_functions.sql` in the Supabase SQL Editor, then reload the app. This repairs the feature-permission RPCs and refreshes the PostgREST schema cache; it does not replace the full `supabase/team_feature_permissions.sql` migration, which also installs the feature access policies and triggers.

The Admin dashboard shows Manager, Staff, and Viewer counts, names, email addresses, invitation status, and added dates. To support saved teammate names and invitations on an existing project, run `supabase/repair_business_member_directory.sql` after the shared-business migration. The `supabase/shared_businesses_bank_import.sql` migration includes this change for new setups. Only the Admin can view or change feature access by role.

## Paystack API endpoints
- POST /api/paystack/initialize
- GET /api/paystack/verify (Paystack return URL; server-side verification)
- POST /api/paystack/verify (authenticated status check)
- POST /api/paystack/webhook
- POST /api/invoices/pay/[token]/initialize
- POST /api/invoices/pay/verify

## Deployment
This project is set up for deployment to Vercel. Add the same environment variables in your Vercel project settings.
During testing, the dashboard remains available to signed-in users without a payment and access-fee checkout initialization returns a temporary disabled response. After testing, enable the access-payment flow and apply `supabase/access_entitlements.sql` before launching paid access. Set `NEXT_PUBLIC_SITE_URL` to the deployed HTTPS origin, configure Paystack's webhook to `https://your-domain/api/paystack/webhook`, and set the server-only `ACCESS_FEE_KOBO` to the amount shown on the pricing page. Never expose `SUPABASE_SERVICE_ROLE_KEY` or `PAYSTACK_SECRET_KEY` as `NEXT_PUBLIC_*` variables.

## Environment variables
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- INVOICE_LINK_SECRET (optional; defaults to SUPABASE_SERVICE_ROLE_KEY)
- EMAIL_SMTP_HOST
- EMAIL_SMTP_PORT
- EMAIL_SMTP_USER
- EMAIL_SMTP_PASS
- EMAIL_FROM
- CRON_SECRET
- PAYSTACK_SECRET_KEY
- NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY
- NEXT_PUBLIC_SITE_URL
- ACCESS_FEE_KOBO (server-only; defaults to 500000 kobo; keep aligned with the displayed fee)

Invoices and quotes can be sent by email with a PDF attachment. Configure the SMTP values above and add each customer's email address. For Gmail SMTP, use `smtp.gmail.com` with port `465` (SSL) or `587` (STARTTLS), set `EMAIL_SMTP_USER` to the full Gmail address, and use a Google App Password—not the account sign-in password. App Passwords require 2-Step Verification. If Gmail returns `535-5.7.8`, generate a new App Password in the Google Account security settings, replace `EMAIL_SMTP_PASS` in Vercel, and redeploy; never share the password. An optional invoice download and Paystack checkout link requires a publicly reachable HTTPS `NEXT_PUBLIC_SITE_URL`; signed links expire after seven days. Paystack invoice checkout also requires `PAYSTACK_SECRET_KEY`; configure the Paystack dashboard webhook to call `/api/paystack/webhook` so completed payments are recorded even if the customer does not return to the site. Overdue reminders and recurring-draft generation run daily at 09:00 UTC. Set a long random `CRON_SECRET` in `.env.local` and Vercel; Vercel sends it to the scheduled endpoint. Recurring schedules only create drafts; review and issue them before sending. On Vercel, set `NEXT_PUBLIC_SITE_URL` to the production HTTPS URL and redeploy after changing environment variables. Keep SMTP, `CRON_SECRET`, signing, and Supabase service-role values server-side in `.env.local` and Vercel settings.

Sales and expenses created while offline are stored in the browser's local storage for the signed-in account and sync when the connection returns. Keep the Sales or Expenses page open to record entries while offline; offline-created sales still validate stock when they sync. Receipt photos require an internet connection and are stored in a private bucket. Cash-flow forecasts use invoice due dates and the previous 30 days of expenses; actual collections and future spending can differ from estimates. Restock suggestions use the last 30 days of recorded product sales plus the configured low-stock threshold.
