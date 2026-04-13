# Payment Flow Review (2026-04-13)

## Scope check result
Repository currently contains no application source code (only `.gitkeep`).
Because of that, I cannot verify actual runtime payment route wiring, success/fail handling, or role-upgrade triggers from existing implementation.

## What should be verified in code (checklist)

### 1) Payment button -> route mapping
- Ensure the payment CTA calls a single backend endpoint (e.g. `POST /api/payments/checkout-session`) instead of directly mutating role on frontend.
- Log and assert `planId`, `userId`, and idempotency key on request.

### 2) Success / fail handling
- Use provider webhook as source of truth for final status (`paid`, `failed`, `expired`).
- Frontend success page should only display optimistic state; backend should confirm via payment/session lookup.
- Persist transaction status in DB so refresh does not lose state.

### 3) Role upgrade trigger (agent role)
- Upgrade role only after verified webhook event (`payment_intent.succeeded` or equivalent).
- Make role update idempotent:
  - unique constraint by `payment_id` or `invoice_id`
  - if already upgraded, return success without duplicate writes.

## Edge case fixes

### Edge case A: Payment done but role not changed
Potential causes:
- webhook not configured / signature mismatch
- async job failure after payment success
- race condition: UI redirect before backend finalization

Fix recommendations:
1. Add webhook retry-safe handler with signature verification.
2. Store event processing table (`event_id`, `processed_at`, `status`, `error`).
3. Add compensation job: scan successful payments with non-upgraded users and re-run role sync.
4. Add user-facing endpoint `GET /api/payments/me/latest-status` to reconcile role/state.

### Edge case B: Status disappears after refresh
Potential causes:
- status only in React/local state
- query params cleared without backend persistence

Fix recommendations:
1. Persist payment session + status in DB tied to user.
2. On app load, fetch latest payment status from backend and hydrate store.
3. Keep `pending`/`processing` state until webhook confirmation arrives.
4. Display deterministic states: `processing`, `success`, `failed`, `requires_action`.

## Minimal robust flow (recommended)
1. Frontend -> `POST /api/payments/checkout-session`
2. Redirect to provider checkout
3. Provider webhook -> backend verifies -> upsert payment record -> upgrade role
4. Frontend return page -> call `GET /api/payments/session/:id`
5. App boot -> call `GET /api/payments/me/latest-status` to survive refresh

## Observability
- Add structured logs with correlation id (`checkout_session_id`, `payment_intent_id`, `user_id`).
- Add metrics:
  - `payment_success_total`
  - `payment_webhook_fail_total`
  - `role_upgrade_fail_total`
- Alert if successful payment without role upgrade > 5 minutes.
