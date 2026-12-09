<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/icon-dark.svg">
    <img src="docs/assets/icon-light.svg" width="96" alt="Car Rental app icon: a car inside a letter C">
  </picture>
</p>

<h1 align="center">Car Rental Web</h1>

<p align="center"><b>The customer and admin web client for the Car Rental API: browse cars, request dates and pay as a customer; confirm rentals and run the fleet as an admin.</b></p>

<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-111111?style=flat&colorA=111111&colorB=2563eb" alt="MIT license"></a>
<a href="https://github.com/TheOdrig/car-rental-web/releases/latest"><img src="https://img.shields.io/github/v/release/TheOdrig/car-rental-web?style=flat&colorA=111111&colorB=2563eb&label=release" alt="Latest release"></a>
<img src="https://img.shields.io/badge/platform-web-111111?style=flat&colorA=111111&colorB=2563eb" alt="Web app">
<a href="https://github.com/TheOdrig/car-rental-api"><img src="https://img.shields.io/badge/backend-car--rental--api-111111?style=flat&colorA=111111&colorB=2563eb" alt="Backend: car-rental-api"></a>
</p>

<p align="center">
  <img src="docs/images/screenshots/home.webp" width="860" alt="Home page in the dark theme with a pickup and return date search over a photo of a dark sedan">
</p>

| Browse cars | Car detail | Admin dashboard | Phone (390 px) |
| --- | --- | --- | --- |
| <img src="docs/images/screenshots/cars.webp" width="200" alt="Car list with search and filters"> | <img src="docs/images/screenshots/car-detail.webp" width="200" alt="Car detail with booking dates"> | <img src="docs/images/screenshots/admin-dashboard.webp" width="200" alt="Admin dashboard with daily summary and revenue"> | <img src="docs/images/screenshots/cars-mobile.webp" width="200" alt="Car list on a 390 pixel wide phone"> |

Screenshots were taken against the API running from Docker Compose with its seed data.

This is a portfolio project, built to show how a Next.js client is structured, kept in step with an API contract and verified. It is not deployed anywhere, and Stripe runs in test mode only.

**Contents:** [What it does](#what-it-does) · [Quick start](#quick-start) · [Architecture](#architecture) · [Highlights](#highlights) · [Status](#status) · [Stack](#stack) · [Verify](#verify) · [License](#license)

## What it does

- **Customers** browse and filter the catalogue, check availability, request a rental and pay once an admin has approved it. Proof: [`src/app/cars`](src/app/cars), [`pay-rental`](src/features/pay-rental).
- **Admins** work through a dashboard, alerts, rentals, fleet, users, damages and late returns. Proof: [`src/app/(admin)/admin`](src/app/%28admin%29/admin).
- **Prices** can be shown in several currencies, and the app has a light and a dark theme. Proof: [`exchange-rates` route](src/app/api/exchange-rates).
- **Accessibility and mobile checks** run in Playwright with axe-core. Proof: [`e2e/a11y.spec.ts`](e2e/a11y.spec.ts), [`e2e/mobile-overflow.spec.ts`](e2e/mobile-overflow.spec.ts).

## Quick start

You need Node 22 and Docker.

1. In a checkout of [car-rental-api](https://github.com/TheOdrig/car-rental-api), run `docker compose up --build`. The API starts on http://localhost:8082 with seed data and a stub payment gateway.
2. In this repository, run `cp .env.example .env.local`.
3. Set `JWT_SECRET` in `.env.local` to the API's signing secret. The API's `dev` profile defaults to `dev-only-jwt-secret-do-not-use-outside-local-development-0123456789`; use that for local work.
4. Run `npm ci`, then `npm run dev`.
5. Open http://localhost:3000. The seed includes an admin account (`admin` / `Admin123!`).

Without a `pk_test_` Stripe key, the pay page refuses to render the card form, by design. To remove the API stack and its local data, run `docker compose down -v` in the API checkout.

## Architecture

The source follows Feature-Sliced Design (`app`, `widgets`, `features`, `entities`, `shared` under [`src`](src)), and ESLint restricts cross-layer imports. The browser never talks to the API: it calls Next route handlers under [`src/app/api`](src/app/api), which call the API from the server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bff-dark.svg">
    <img src="docs/assets/bff-light.svg" width="860" alt="The browser sends cookies to proxy.ts, which passes the request to Next route handlers; the handlers call the Car Rental API with a bearer token, and proxy.ts renews sessions against the API for protected paths">
  </picture>
</p>

## Highlights

| Topic | What it does | Proof |
| --- | --- | --- |
| Layer boundaries | ESLint restricts cross-layer imports. Architecture tests check slice entry points and entity cross-imports (`@x`). | [`eslint.config.mjs`](eslint.config.mjs), [`fsd-boundaries.test.ts`](src/__tests__/architecture/fsd-boundaries.test.ts), [`misc.test.ts`](src/__tests__/architecture/misc.test.ts) |
| Session handling | Tokens live in httpOnly cookies. Concurrent refreshes share one request per refresh token. | [`auth-cookies.ts`](src/shared/server/auth-cookies.ts), [`upstream.ts`](src/shared/server/upstream.ts) |
| Request guards | Guarded mutations reject cross-origin requests with 403. Guarded POST, PUT and PATCH requests reject unsupported media types with 415. | [`route.test.ts`](src/shared/server/__tests__/route.test.ts) |
| API contract | Types are generated from a committed OpenAPI snapshot. The gate checks for drift. | [`scripts/contract.mjs`](scripts/contract.mjs), [`upstream-contract.test.ts`](src/shared/server/__tests__/upstream-contract.test.ts) |
| Errors | RFC 9457 problem details become a typed `ApiError`; an unreachable API is a 503, a timeout a 504 | [`route.test.ts`](src/shared/server/__tests__/route.test.ts), [`upstream.test.ts`](src/shared/server/__tests__/upstream.test.ts) |
| Payments | Stripe Payment Element with `redirect: 'if_required'`, polled with back-off, `pk_test_` keys only | [`pay-rental.test.tsx`](src/features/pay-rental/__tests__/pay-rental.test.tsx), [`env-stripe.test.ts`](src/shared/server/__tests__/env-stripe.test.ts) |
| Safe redirects | The callback checks redirect paths for same origin. The OAuth callback compares equal-length state buffers with `timingSafeEqual`. | [`oauth-state.ts`](src/app/api/auth/_lib/oauth-state.ts), [OAuth callback](src/app/api/auth/callback/%5Bprovider%5D/route.ts) |

## Status

| Area | State | Checked on |
| --- | --- | --- |
| Local gate (`scripts/verify.sh`: lint, contract, types, unit and architecture tests, audit, build) | Tested: all steps passed | 2026-12-09 |
| Quick start against the API stack | Not re-run for this README | n/a |
| End-to-end tests against the real API (`npm run test:e2e:stack`) | Not re-run for this README | n/a |
| Stripe payments | Test mode only | n/a |
| Public deployment | Not built | n/a |
| Hosted CI | Not built; the local gate is the check | n/a |

Limits: a single-maintainer portfolio client for one backend, not a production storefront. It has no deployment, and the pay page needs a `pk_test_` key.

## Stack

Next.js 16.4 (App Router) with React 19.2 and TypeScript 5 on Node 22, TanStack Query 5, Zustand 5, Zod 4, Tailwind CSS 4, Radix UI, Stripe Elements, and Vitest 4, Testing Library, MSW and Playwright with axe-core for tests. Exact versions are in [`package.json`](package.json).

## Verify

```bash
bash scripts/verify.sh
```

On Windows use [`scripts/verify.ps1`](scripts/verify.ps1). It checks the Node version and that no local-only or planning files are tracked, then runs lint with zero warnings, the contract check, type check, the unit and architecture tests, a dependency audit and the production build. End-to-end tests against the real API run with `npm run test:e2e:stack`, after preparing the API as described in the [E2E stack guide](docs/testing/E2E_STACK.md).

Environment variables are listed in [`.env.example`](.env.example).

More: [architecture and developer documentation](docs/README.md) · [security policy](SECURITY.md)

## License

[MIT](LICENSE). Built by [Mehmet Akif Uludağ](https://github.com/TheOdrig).
