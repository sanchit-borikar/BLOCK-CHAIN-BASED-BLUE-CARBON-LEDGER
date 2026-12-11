# Blue Carbon Ledger — UI Prototype

**A front-end prototype for exploring blue-carbon project and credit workflows.**

[![CI](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER)](LICENSE)
[![Top language](https://img.shields.io/github/languages/top/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER)](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER)
[![Last commit](https://img.shields.io/github/last-commit/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER)](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER/commits/main)

This repository contains a Vite, React, and TypeScript web app with account screens, project submission, role-specific dashboards, a marketplace, and transaction-history views. It is a product prototype; the current source does not include a Solidity contract or a verified on-chain carbon-credit flow.

## What is implemented

- React Router screens for sign-in, sign-up, project submission, NGO and MNC dashboards, marketplace, profile, and transaction history.
- Firebase client initialization and a Supabase client used by the app.
- Gemini-powered assistant calls from browser code. A browser-exposed API key is not safe for a public deployment; move these calls behind a server endpoint before enabling a real key.

The repository does **not** establish real-time satellite or IoT monitoring, carbon verification, deployed smart contracts, or measured environmental impact. The README keeps those as future work rather than current features.

## Architecture

```mermaid
flowchart LR
  User[User] --> Browser[React + Vite browser app]
  Browser --> Router[React Router screens]
  Router --> Flows[Submission, dashboards, marketplace]
  Browser --> Firebase[Firebase client configuration]
  Browser --> Supabase[Supabase client]
  Browser -. current prototype .-> Gemini[Gemini calls from browser code]
  Note[No contract source or server-side key proxy in this repository] --- Browser
```

## Run locally

Requirements: Node.js and npm.

```sh
git clone https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER.git
cd BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER
npm ci --legacy-peer-deps
cp .env.example .env
npm run dev
```

Configure the Firebase and Supabase **public client** values in `.env`. The Supabase client requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. Vite variables are included in browser assets; never put a service-role key, database password, Pinata secret, or other private credential in a `VITE_*` variable.

Some pages call Gemini directly from the browser. Do not add a real Gemini key to a public build. Those calls need a server-side proxy before a public deployment.

## Checks

```sh
npm run lint
npm run build
```

There is no test script or application test suite in the current repository. A full `npm run lint` currently reports existing issues in untouched files; CI lints changed JavaScript/TypeScript files and runs the production build. The install command uses `--legacy-peer-deps` for the current React 18 / React Leaflet 5 peer mismatch; aligning those versions is a follow-up improvement.

## Screenshots

<!-- Replace these paths with real captures before publishing. -->

![Project submission flow](docs/screenshots/blue-carbon-submission.png)
<!-- Capture: start at the project submission route and show the form before submission; use fictional project details only. -->

![Marketplace prototype](docs/screenshots/blue-carbon-marketplace.png)
<!-- Capture: show the marketplace page with sample content; make clear in the caption that values are prototype data, not verified credits. -->

## Engineering notes

The code brings several independently configured client services into one browser app. Keeping publishable client configuration separate from server secrets is a key deployment requirement.

**Personalize before publishing:** add a specific implementation challenge you faced and the lesson you took from it.

## Roadmap

- Move Gemini requests behind an authenticated server endpoint.
- Migrate the legacy `@google/generative-ai` client to Google's current JavaScript SDK.
- Document which screens persist data and which remain presentation-only.
- Add tests for real form validation and data transformations.
- Add and document the carbon-credit contract only if it is implemented and deployed for a clearly named test network.
- Replace prototype claims and sample data with verified, source-attributed data.

## License

MIT. See [LICENSE](LICENSE).

## Links

- [Source code](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER)
- [Issues](https://github.com/sanchit-borikar/BLOCK-CHAIN-BASED-BLUE-CARBON-LEDGER/issues)



