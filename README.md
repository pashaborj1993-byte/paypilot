# PayPilot

**Chat drafts an invoice. Nothing is recorded until you approve it.**

PayPilot is an AI invoicing desk for freelancers. Type one sentence such as "Invoice Maya Chen for 6 hours of brand design at $140", and Grok drafts the invoice. A person approves it, PayPal opens the checkout, and only PayPal can mark the bill paid. The model never touches money.

[![Watch the 3-minute demo](https://img.shields.io/badge/Watch-3--minute%20demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=5hz2C9kJWPw)
[![Live app](https://img.shields.io/badge/Open-live%20app-0070BA?style=for-the-badge&logo=paypal&logoColor=white)](https://plaza-daisy-cliff-arrow.grok.me)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB)
![TanStack Start](https://img.shields.io/badge/TanStack%20Start-FF4154)
![PostgreSQL](https://img.shields.io/badge/Postgres-4169E1?logo=postgresql&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal%20Orders%20v2-003087?logo=paypal&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

| 1. Grok drafts from one sentence | 2. Approved: a PayPal checkout is opened |
|---|---|
| ![The chat turns a sentence into a draft invoice with Approve and Discard](public/media/02-draft.jpg) | ![After approval the bill is on the ledger with an Open in PayPal link](public/media/03-after-approve.jpg) |

## Why it is built this way

Letting an AI agent near payments is only safe if the agent cannot move money. PayPilot draws that line in code:

| Step | Who decides |
|---|---|
| Draft the invoice, find the oldest unpaid bill | Grok (or a local parser with no API key) |
| Record the bill and open a checkout | A signed-in person pressing **Approve** |
| Mark the bill paid | PayPal, through a signature-verified webhook or an order status of `COMPLETED` |

Other guards:

- Every PayPal order is created with `PayPal-Request-Id` set to the bill's database id, so a retry never opens a second checkout.
- Webhook calls are verified with PayPal's signature, and the webhook host comes from configuration, never from the request.
- Each signed-in user gets 20 Grok calls per UTC day.
- Teams: the owner can invite a teammate by email, and the invite never moves someone out of a team they already have.

## Features

- Chat-first invoicing with a live draft card (Approve or Discard)
- Ledger with Download, Remind, Mark paid, Check PayPal and Cancel
- Sign in with email and password, Google or X (Better Auth)
- Shared team ledger with email invites
- Automatic paid status from PayPal webhooks
- Postgres in production (Neon), in-process PGlite for local development

## Sign-in, teams and webhooks

A freelancer says who to bill. Grok may draft the invoice and name the oldest unpaid bill. It cannot open a PayPal checkout until a person approves. PayPal, not the model, is what marks the bill paid.

Sign in with email and a password, or with Google or X. The owner can invite a teammate by email before that person creates an account. When they sign in with the same email, they join that ledger. If they already have their own team, the invite does not move them.

PayPal can mark a bill paid on its own. Set `APP_PUBLIC_URL` and `PAYPAL_ADMIN_EMAIL`, then use **Register PayPal webhook**. PayPal then calls `/api/paypal/webhook`. The call is checked with PayPal's signature. `PAYMENT.CAPTURE.COMPLETED` and `CHECKOUT.ORDER.COMPLETED` mark the matching bill paid. The app does not take the webhook host from the request.

Publishing this app provisions a free Neon Postgres database. In the sandbox preview the same tables use the local database, which resets when the preview process restarts.

PayPal credentials stay in `.env` (see `.env.example`). They are not in this repo. This app's PayPal permissions do not include the Invoicing product, so it uses Checkout orders.

## What is stored where

- The draft lives in the chat until Approve.
- The approved bill is stored on the server, scoped to the team.
- The payable order lives at PayPal. Creating it sends `PayPal-Request-Id` set to the bill's database id, so a retry of that same bill does not open a second checkout.
- Mark paid captures the order only after the payer has approved it.
- Check PayPal reads the order. The ledger is marked paid only when PayPal says `COMPLETED`.

## Run

You need Node 22+. Clone the repo, then:

```bash
cp .env.example .env
npm ci
npm run dev
```

Open http://localhost:8080. Create an account with email and a password. Google and X only work on the Grok preview or a deployed Grok app. Email and password work on localhost with no extra auth variables.

On any other host, set `BETTER_AUTH_URL` to that exact origin (for example `https://paypilot.example.com`) and set `BETTER_AUTH_SECRET` to a long random string. Without `BETTER_AUTH_URL`, sign-up is rejected because the app only trusts localhost and `*.grok-sandbox.com`.

Put these in `.env`:

| Name | Where it comes from | What breaks without it |
|---|---|---|
| `PAYPAL_CLIENT_ID` | PayPal Developer Dashboard → Apps & Credentials → Sandbox | Approve cannot open a checkout |
| `PAYPAL_CLIENT_SECRET` | Same app, Secret | Same |
| `PAYPAL_ENV` | `sandbox` | Do not change this for the demo |
| `XAI_API_KEY` | xAI console | The desk drafts with a local parser instead of Grok. Signed-in users get 20 Grok calls per UTC day. |
| `PAYPAL_ADMIN_EMAIL` | The email you sign in with | Only that address can register the webhook |
| `APP_PUBLIC_URL` | The public https origin, no path | Webhook registration is refused. The request host is ignored. |
| `PAYPAL_WEBHOOK_ID` | Leave empty | A value here blocks a new registration |
| `DATABASE_URL` | Leave empty | Empty uses the local database. A Neon URL uses Neon |
| `BETTER_AUTH_URL` | The public origin, if you are not on localhost | Sign-up returns "Invalid origin" |
| `BETTER_AUTH_SECRET` | A long random string, on that host | Sessions are not stable across restarts |

Try: “Invoice Maya Chen for 6 hours of brand design at $140”. Read the draft. Approve. PayPal sandbox opens the order. Nothing is sent to PayPal before Approve.

To pay it, open the approval link and sign in as the **sandbox personal account** from PayPal Developer Dashboard → Testing Tools → Sandbox Accounts. Do not use a live PayPal login. The business sandbox app above is the seller. The personal sandbox account is the buyer.

## Tools

- PayPal Checkout Orders v2 (sandbox): create order, capture after the payer approves, read order status, delete and replace the webhook, verify webhook signatures.
- Grok `grok-4.5` via `https://api.x.ai/v1/chat/completions`: turns one sentence into a draft and names the oldest unpaid bill. The open bills are read from the server, not from the browser. No sponsor tool is used. Sponsor tools are optional.

## Project layout

```
src/lib/paypilot/agent.ts        Grok prompt and tool calls
src/lib/paypilot/interpret.ts    local parser used when no API key is set
src/lib/paypilot/policy.ts       what the model may and may not do
src/lib/paypilot/paypal.server.ts  PayPal Orders v2 client
src/lib/paypilot/webhook.ts      webhook signature verification
src/lib/paypilot/ledger*.ts      bills, teams and status changes
migrations/                      SQL schema, applied on build
docs/test-shots/                 screenshots from the test run
```

## Tests

```bash
npm test          # unit tests for the ledger, money, matching, auth gate and scripts
npm run typecheck
npm run lint
```

## Author

Built by **Pasha** ([@pashaborj1993-byte](https://github.com/pashaborj1993-byte)). I build AI agents, payment flows and automation that keep a human in control. Open to freelance work: reach out through my GitHub profile.

## License

[MIT](LICENSE)
