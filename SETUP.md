# ReviewCard setup

The product is a folder of plain web pages. No server, no database, no monthly bills.

## 1. Where it lives

The site is live at **https://kenv1988.github.io/reviewcard/**

It is hosted free by GitHub Pages, from the `gh-pages` branch of the repository `KenV1988/reviewcard`. To change a file yourself:

1. Open https://github.com/KenV1988/reviewcard and switch the branch dropdown from `main` to `gh-pages`.
2. Open the file, tap the pencil icon, make the change, then tap "Commit changes".
3. The live site updates in about a minute.

## 2. Take payments (Stripe)

1. Create a Stripe account at https://stripe.com.
2. In Stripe, create a **Payment Link** for a one-time product, e.g. "ReviewCard print-ready file", €9.
3. In the Payment Link settings, under "After payment", choose **Don't show confirmation page – redirect customers to your website** and enter:

   `https://kenv1988.github.io/reviewcard/?unlock=YOUR-SECRET-WORD`

4. Open `index.html` on GitHub (see step 1). Search for `SETTINGS`. Fill in:

   ```
   PAYMENT_LINK: "https://buy.stripe.com/....",   <- your Stripe Payment Link
   UNLOCK_CODE: "YOUR-SECRET-WORD",               <- the same word as in step 3
   SUPPORT_EMAIL: "you@yourdomain.com"            <- optional
   ```

5. Commit the change.

## 3. Test before telling anyone

1. In Stripe, switch to test mode, make a test Payment Link and pay with card `4242 4242 4242 4242`.
2. Confirm you land back on your site and see "Unlocked".
3. Download a poster and scan the QR code with your phone.

## 4. Fill in your details

1. Open `legal.html` on GitHub and replace every `[PLACEHOLDER]` with your details: date, company name, registry code, address, email, hosting provider (GitHub Pages).
2. If you change the price, change it in three places in `index.html`: `PRICE_LABEL`, the Stripe Payment Link, and `"price":"9"` near the top.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The poster maker and home page |
| `legal.html` | Terms and privacy page |
| `restaurants/`, `salons/`, `clinics/`, `garages/`, `hotels/`, `trades/` | Pages for each business type, to be found on Google |
| `og-image.png` | The picture shown when the link is shared |
| `robots.txt` | Tells search engines they may list the site |

## Good to know

- The repository is public, so anyone can read the files, including the secret word. That adds nothing new: the word is already visible in the page source of any site built this way.

- The unlock is stored in the customer's browser. If they change device, give them the secret word to type under "Already paid?".
- The unlock check runs in the browser, so a technical person could get around it. At €9, aimed at shop owners, that is an acceptable trade for having no server. If sales grow, move the check to a small server function.
- Change the secret word now and then (update it in both Stripe and `index.html`).
- The terms and privacy page is a starting template, not legal advice. Have it checked, and check your VAT obligations, before selling.
