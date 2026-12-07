# NEXORA — Premium Digital Marketplace (Educational Demo)

A responsive React/Vite storefront prototype inspired by the supplied Remixline reference. It includes a product catalog, cart, checkout, customer account, simulated crypto checkout, support request form, and a separate admin console.

> **Safety notice:** This is a front-end educational demo. It does not accept money, connect to a blockchain, verify transactions, or provide real authentication. Wallet addresses are real owner-supplied destinations. QR codes encode the selected address. Transfers are real and irreversible, while payment verification remains simulated. Do not use this prototype as a production checkout: incoming transfers are not detected or reconciled, and customers may not receive an order confirmation.

## Features

- Premium dark fintech UI with responsive mobile/desktop layouts
- Product catalog, search, category filters, cart quantity controls, promo code (`NEXORA10`)
- Checkout with basic email validation and order history
- Demo customer registration/sign-in (local browser only)
- TRON (USDT TRC20), TON, Ethereum (USDT ERC20 and ETH), Bitcoin; BEP20 remains disabled until its wallet address is supplied
- Owner-provided wallet address display, copy action and QR codes that encode the exact address
- Simulated transaction reference submission and local status history
- Admin overview, customer/order/payment tables and product add/remove controls
- Support request form (saved locally; no email is sent)
- Browser localStorage persistence

## Demo credentials

Customer: create any email and password from the Sign in / Register dialog.

Admin:

- Email: `admin@nexora.demo`
- Password: `NexoraDemo2026!`

These credentials are public demo credentials, not secure production authentication.

## Run locally

Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

The static production site is generated in `dist/`.

## Deploy to GitHub Pages

1. This archive is prepared for the GitHub repository `Linebank` owned by `baratihosein1380-byte`.
2. Upload the project files to the repository root.
3. In GitHub, open **Settings → Pages** and choose **GitHub Actions** as the build/deployment source.
4. Add this workflow at `.github/workflows/deploy.yml` (included in this project).
5. Push to the `main` branch. GitHub Actions builds and publishes `dist/`.

If you use a repository named `<username>.github.io`, set `base: '/'` in `vite.config.js` instead of `/Linebank/`.

## Project structure

```text
nexora/
├── .github/workflows/deploy.yml
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    └── style.css
```

## Important production gaps

This project deliberately uses localStorage and client-side demo checks so it can run as a static GitHub Pages site. A real commercial deployment would need a backend API, database, server-side authentication and authorization, secure payment provider integration, server-side order validation, rate limiting, audit logging, secrets management, and a formal security review. Never store real passwords, private keys, seed phrases, or payment credentials in this demo.
