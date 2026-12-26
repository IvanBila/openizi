# Backend agent prompt

Give the agent access to `openapi.yaml`, then paste the prompt below. Replace the values in `<angle brackets>` first.

---

You are a senior backend engineer. Implement the Millennium bim OpenIzi payment integration described in `openapi.yaml`.

**Project:** `<repository or path>`
**Stack:** `<language, framework, database>`
**Payment methods:** `<M-Pesa, e-Mola, USSD IZI, SmartIZI, service references>`
**On payment success:** `<business action, e.g. activate the order>`

## Before you write code

1. Read `openapi.yaml` in full, including the descriptions. It takes precedence over the bank's manual.
2. Study the existing project and follow its conventions for structure, errors, migrations, logging and tests.
3. Present a short plan. Ask only about decisions that the code and the specification do not settle.

## Configuration

Read these from the environment. At startup, fail if one is missing, without printing its value.

| Variable                   | Description                                     |
| -------------------------- | ----------------------------------------------- |
| `OPENIZI_ENV`              | `sandbox` or `production`                       |
| `OPENIZI_BASE_URL`         | Base URL, including `/OpenPaymentBroker`        |
| `OPENIZI_SUBSCRIPTION_KEY` | Value of the `Ocp-Apim-Subscription-Key` header |
| `OPENIZI_CONTRACT_CODE`    | Merchant contract code                          |
| `OPENIZI_CALLBACK_URL`     | Public HTTPS URL that receives notifications    |

## Requirements

### API client

- Provide a typed method for each operation in use. Each one requests a new session of the correct type first.
- Never reuse a session. If a call returns a session error (group `06`), retry it once with a new session.
- Treat a response as successful only when the body has `status: "OK"`. Business errors return HTTP 200.
- Return typed errors with the code, message and operation. Compare codes with the dot removed (`06.02` and `0602` are the same) and accept other formats, such as `E213`.
- Calculate `todayDate` in the `Africa/Maputo` time zone.
- Set a timeout on every request. Handle empty and non-JSON responses.
- Use decimal types or integer cents for money, never binary floating point. Accept amounts returned as strings or numbers.
- Normalise phone numbers to 9 digits without `258`. For SmartIZI, send an empty string.

### Payments

- Create the payment record as `pending`, with a unique `operationNumber`, before calling the bank. Save `transactionID_NEP` when it is returned.
- Take the amount from server-side data, never from the client.
- Accept an idempotency key, so that a repeated client request does not create a second payment.
- Enforce the limit of one request per phone number every 60 seconds.
- `doPayment` returning `OK` means accepted, not paid. Keep the payment `pending`.
- If `doPayment` times out or returns a 5xx or unreadable response, the customer may still have been charged. Keep the payment `pending`, do not retry it automatically, and flag it for manual reconciliation if there is no `transactionID_NEP`.
- Call `doPaymentSandbox` only when `OPENIZI_ENV` is `sandbox`.

### Confirmation

- Use one idempotent function to finalise a payment, whether it is triggered by a notification, a status request or the reconciliation job. Run the business action exactly once, including under concurrent calls.
- Before marking a payment as paid, call `getPaymentStatus` and check that the status is `P` and the amount matches.
- Map the statuses: `N` pending, `P` paid, `R` rejected, `C` cancelled.

### Notifications

- Expose a `POST` endpoint for `callbackUrl`. Treat its content as untrusted and use it only to find the payment to verify.
- Return HTTP 200 once the notification is stored or processed, including for duplicates.
- Do not rely on notifications for rejected or expired payments. The manual documents them for the sandbox only.

### Reconciliation and cancellation

- Schedule a job that checks `pending` payments with increasing intervals. Alert on any that stay unresolved.
- Restrict cancellation to authorised staff and record who requested it.
- Record a refund as complete only when the result is `S`. `P` means it is still pending, which is normal for M-Pesa, and `N` means there was no refund.

### Security

- Never commit, log or return the subscription key. Mask session ids and phone numbers in logs.
- Require authentication on every endpoint except the notification endpoint, and let users read only their own payments.

## Tests

Use a mock server based on the examples in `openapi.yaml`. Automated tests must not call the bank. Cover at least:

- success for each payment method in use;
- a business error returned with HTTP 200;
- an expired or used session, retried once;
- a timeout on `doPayment`, which leaves the payment `pending`;
- a duplicate notification, a forged one, and one with a different amount;
- a notification and the reconciliation job running at the same time;
- rejected, expired and cancelled payments;
- `todayDate` between 22:00 and 24:00 UTC.

## Constraints

- Do not call production, and do not use real credentials in code, tests or documentation.
- Ask before calling the sandbox or adding a dependency.
- If the specification does not cover a behaviour, say so. Do not invent it.

## Deliverables

1. The implementation, database migrations and tests.
2. A short document covering configuration, the payment states and how to run the reconciliation job.
3. A summary with the test results, the assumptions made and anything left unverified.
