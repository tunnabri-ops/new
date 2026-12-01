# Flix Stream Hub — Premium Subscriptions in Bangladesh

**Nahid OTT** — a premium-subscription shop for Bangladesh. Buy Netflix, Spotify,
Google Gemini, VPN and more, pay in Bangladeshi taka with bKash, Nagad or Rocket,
and get your account delivered within 15 minutes.

🔴 **Live shop:** https://nahid-ott.vercel.app

## What it is

Flix Stream Hub is a single-page storefront for premium digital subscriptions,
built for customers in Bangladesh:

- **10 products** — streaming, music, cloud storage, and VPN subscriptions
- **Pay in BDT** — bKash, Nagad, and Rocket only
- **Fast delivery** — within 15 minutes of verified payment
- **Full-plan warranty** — support for the whole duration of your plan
- **24/7 WhatsApp support**

## Products

| Product | What you get |
| ------- | ------------ |
| Gemini Pro + 5TB | Google Gemini Pro with 5 TB cloud storage |
| Netflix Premium 4K | Netflix Premium, 4K Ultra HD |
| Amazon Prime Video | Amazon Prime Video subscription |
| HBO Max | HBO Max streaming |
| Spotify | Spotify Premium |
| Disney+ + Hulu | Disney+ and Hulu bundle |
| Apple TV+ | Apple TV+ streaming |
| Bongo | Bongo subscription |
| Chorki | Chorki subscription |
| Nord VPN | NordVPN subscription |

Prices are shown on the live shop and may change — see
https://nahid-ott.vercel.app for current pricing.

## How to order

1. Open https://nahid-ott.vercel.app and pick a product.
2. Pay with **bKash**, **Nagad**, or **Rocket** and keep your **TrxID**
   (transaction ID).
3. Submit your order with the TrxID. Orders are verified by the admin before
   delivery — an order is never marked paid on a payment redirect alone.
4. Your account details are delivered within **15 minutes** of verification.
5. Prefer to order by chat? Message us on WhatsApp: **+880 1410-065538**.

### Coupons

- `WELCOME10` — 10% off
- `NAHID20` — 20% off

Enter the code at checkout. Coupons may change; the live shop shows the
currently active ones.

## Customer accounts

Customers can create an account on the shop to track their orders. Accounts are
session-based — sign in again on a new device or browser to see your order
history.

## Admin panel

The admin panel is hidden from the shop's navigation. The owner opens it at
`https://nahid-ott.vercel.app/#admin` and signs in with the admin password to
manage products, verify payments, and update orders.

## Tech stack

- **Frontend:** a single self-contained `index.html` (HTML + CSS + JavaScript,
  no build step, no backend server)
- **Hosting:** [Vercel](https://vercel.com) — pushing to the `main` branch
  auto-deploys the live shop
- **Checkout:** bKash / Nagad / Rocket with manual TrxID verification by the
  admin; WhatsApp orders via `wa.me`
- **Source layout:**
  - `index.html` — the live shop (the file Vercel serves)
  - `subscription-shop-public.html` — a copy of the same shop page
  - `README.md` — this file

## Run it locally

No install step — just open the file in a browser:

```bash
# from the repo root
python3 -m http.server 8000
# then open http://localhost:8000
```

Or deploy it to any static host (Vercel, Cloudflare Pages, GitHub Pages, Netlify).

## Contributing

Issues and pull requests are welcome. Please keep it honest: no fake payment
confirmations, no placeholder features — an order is only ever marked paid
after real payment verification.

## License

MIT — see [LICENSE](LICENSE).
