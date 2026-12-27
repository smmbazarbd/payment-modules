# SMMBAZAR Payment Modules

Premium payment gateway modules for SMM panels. Each module includes
automatic balance credit, Admin settings for your own credentials, and
a step-by-step install guide inside the zip.

| Module | What it does | Price |
|---|---|---|
| **Bkash Live** | bKash Tokenized Checkout (Live + Sandbox), auto balance credit | **$8** |
| **Cryptomus** | Crypto payments (USDT, BTC, ETH, LTC + more), signed webhook auto credit | **$8** |
| **PayPal** | PayPal REST Orders v2, server-side capture, idempotent credit | **$8** |

---

## 1. Bkash Live — $8
**How it works:** User enters amount on Add Funds → redirected to the
official bKash payment page → pays with bKash number + PIN + OTP →
returns to your panel → payment is verified with bKash (execute + status
check) → balance is credited automatically.
**You need:** A bKash merchant account with Tokenized Checkout access
(Username, Password, App Key, App Secret). Enter them in Admin —
Sandbox mode for testing, Live mode for real payments.
**Currency:** BDT (with exchange-rate setting in Admin).

## 2. Cryptomus — $8
**How it works:** User enters amount on Add Funds → redirected to the
Cryptomus pay page → pays in crypto (USDT, BTC, ETH, LTC + more) →
Cryptomus sends a signed webhook to your panel → signature is verified →
balance is credited automatically.
**You need:** A Cryptomus merchant account (Merchant ID + Payment API
Key). Enter them in Admin. Your Cryptomus merchant account must pass
their moderation before live payments.
**Currency:** USD.

## 3. PayPal — $8
**How it works:** User enters amount on Add Funds → redirected to
PayPal checkout → approves payment → returns to your panel → payment is
captured and verified server-side (amount, currency, reference) →
balance is credited exactly once, even if the page is refreshed.
**You need:** A PayPal Business account with REST API app credentials
(Client ID + Secret Key). Enter them in Admin — Sandbox mode for
testing, Live mode for real payments.
**Currency:** USD.

---

## What you receive
- The module zip: code files, logo, install SQL, Admin settings, and a
  step-by-step `README-INSTALL.txt`
- No credentials inside — you enter your own merchant credentials

## How to buy
The module code is private. To buy any module, contact us directly —
after payment you receive the module zip / private access.

- WhatsApp: [01309201310](https://wa.me/8801309201310)
- Email: smmbazarpanel@gmail.com
- Website: [smmbazar.com](https://smmbazar.com)
