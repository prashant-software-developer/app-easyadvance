# EasyAdvance

> Invoice advances for freelancers and gig workers: get most of an unpaid invoice today instead of waiting 30, 60 or 90 days.

**Status:** Prototype (UI, March 2026) · **Stack:** Next.js, TypeScript, Tailwind CSS, shadcn/ui

## About

EasyAdvance (shown in the app as *Cash Flow Companion*) is a fintech product concept for Indian freelancers. You upload an unpaid invoice, the app offers an advance of up to 97% within 48 hours, and the rest is released when your client pays. This repository is the full clickable prototype, from the landing page through onboarding, the dashboard and subscription billing, with sample data in place of a live backend.

## Features

- **Landing page:** cash-flow calculator ("how much can you get today?"), how it works in three steps, pricing comparison with other options, trust section.
- **Onboarding:** sign-up, KYC form, bank linking, completion.
- **Dashboard:** invoice upload, invoice list with status, payout options and summary stats.
- **Subscription:** plans from a ₹1 trial upward, usage against invoice-volume limits, billing history.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| UI | Tailwind CSS, shadcn/ui (Radix UI), lucide-react |
| Forms | react-hook-form, zod |

## Getting started

Requires Node.js 18 or newer and pnpm (npm also works).

```bash
git clone https://github.com/prashant-software-developer/app-easyadvance.git
cd app-easyadvance
pnpm install
pnpm dev        # http://localhost:3000
```

Routes: `/` (landing), `/onboarding`, `/dashboard`, `/subscription`.

## Project structure

```text
app/                       pages: landing, onboarding, dashboard, subscription
components/                landing sections (hero, calculator, how it works, pricing, trust, CTA)
components/onboarding/     sign-up, KYC, bank linking steps
components/dashboard/      invoice upload and list, payout options, stats
components/subscription/   plans, usage, billing history
components/ui/             shadcn/ui primitives
```

## Next steps

Add authentication, invoice storage and parsing, a real KYC and bank-linking provider, and the underwriting rules behind the advance offer.

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
