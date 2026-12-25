<img src=".github/banner.jpg" alt="Insignia Crypto: one transfer on its way from one wallet to another" width="100%">

# Insignia Crypto

A small wallet in the browser. Top up, type a username and an amount, press Transfer, and the money moves to their account. The dashboard shows your balance and your transfers, the Transactions page filters them and exports a CSV, and Top Transacting Users ranks who sent the most, with a bar chart.

This is the React side of [insignia-crypto-backend](https://github.com/nerufuyo/insignia-crypto-backend). Balances are simulated and there is no blockchain.

## Starting it

Backend first, on port 3001. Then:

```sh
npm install
cp .env.example .env    # VITE_API_BASE_URL, http://localhost:3001 by default
npm run dev             # http://localhost:5173
```

## Reading the numbers

The backend returns your 10 largest transfers, without top-ups. The screens are built from that list:

| Label | What it counts |
|---|---|
| Total Balance | Your current balance |
| Total Transactions | The transfers in that list, 10 at most |
| Total Top-ups | Money received from other users, within the list |
| Total Transfers | Money you sent, within the list |
| Top-up, on the Transactions page | A transfer you received |

## Putting it online

`npm run build` writes `dist`. There is config for Vercel (`vercel.json`) and Cloudflare (`wrangler.jsonc`), with steps in [documentation/DEPLOYMENT_GUIDE.md](documentation/DEPLOYMENT_GUIDE.md). Point `VITE_API_BASE_URL` at your own backend first, because the address in `.env.production` is offline.

React 19, TypeScript, Vite, Tailwind CSS 4 and Recharts.
