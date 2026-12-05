# The Hidden Note Fragrance: store website

A fast, animated store for The Hidden Note. It works in two modes, using the same files:

| Mode | Where it runs | What works |
| --- | --- | --- |
| **Static** | GitHub Pages (free), no server | Full catalogue, product pages, cart, checkout that sends the order on WhatsApp, animations |
| **Full** | `server.py` (Python) on your computer or a host | Everything above, plus login with OTP, order saving, online payments (Razorpay), coupons, free-shipping bar, reviews with photos, owner dashboard, automatic WhatsApp messages |

The site switches to static mode on its own when it cannot find the server.

## 1. Put it on GitHub Pages (5 minutes)

1. Create a repository (for example `hidden-note`) and upload **every file and folder** from this package to the root of the repo (keep the `images` folder).
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`**, then Save.
3. After a minute your site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## 2. Set your prices

Your Instagram posts show no prices, so the 12 fragrances say **"Price on request"** with an *Ask price on WhatsApp* button until you set one.

- **Static mode:** open `products.json` on GitHub (pencil icon), change `"price": 0` to your price for each product, and commit. A product with a price can be added to the cart and ordered.
- **Full mode:** log in to `/admin.html` and edit prices under **Products**.

## 3. Edit the basics in `config.js`

WhatsApp number, Instagram link, photos for the Instagram section, optional intro video (`reelVideo`), Google Analytics ID and, if you host `server.py` somewhere else, `apiBase`.

## 4. Turn on the full features (optional)

Run the server on your computer to try everything:

```
python server.py
```

Then open http://127.0.0.1:8000 . No packages to install (Python 3.9+). The first start prints your **admin password**; the dashboard is at `/admin.html`.

To use the full features on the live site, host `server.py` on any Python host (Render, Railway, a VPS, PythonAnywhere) and:

1. Set `apiBase` in `config.js` to the server address (for example `https://hidden-note-api.onrender.com`).
2. Set `ALLOWED_ORIGINS` on the server to your GitHub Pages address (for example `https://YOUR-USERNAME.github.io`).
3. Give the server a **persistent disk** and point `DATA_DIR` at it. Without one, many hosts delete `orders.db` (all orders) on every restart.

Server settings are environment variables (all optional):

| Name | What it does |
| --- | --- |
| `ADMIN_PASSWORD` | Dashboard password (a random one is created and printed if you do not set it) |
| `SMS_PROVIDER` | `console` (default, codes only print on the server) or `msg91`, with `MSG91_AUTHKEY` and `MSG91_TEMPLATE_ID` |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Turns on online payments (UPI, cards) |
| `WA_TOKEN`, `WA_PHONE_ID`, `OWNER_ALERT_NUMBER` | Automatic WhatsApp messages, see `WHATSAPP_SETUP.md` |
| `SHIPPING_FEE`, `FREE_SHIPPING_MIN` | Starting shipping settings (editable in the dashboard) |
| `SITE_URL` | Your public address, used by `sitemap.xml` |
| `DATA_DIR`, `ALLOWED_ORIGINS`, `PORT`, `HOST` | Hosting settings |

Never put passwords or keys in the repo. Set them as environment variables on the host.

## What is in the folder

| File | Purpose |
| --- | --- |
| `index.html`, `product.html`, `checkout.html`, `login.html` | Pages |
| `shipping-returns.html`, `privacy.html`, `terms.html` | Policy pages (**drafts: please review and add your exact return rules**) |
| `admin.html`, `admin.js` | Owner dashboard (needs the server) |
| `styles.css`, `theme.css` | Look and animations |
| `script.js`, `login.js`, `boot.js`, `config.js` | Site code and settings |
| `products.json` | Catalogue for static mode |
| `images/products/` | Your product photos |
| `server.py`, `requirements.txt`, `Procfile` | Optional store server |

## Good to know

- Some product photos in the old wax range (Harbour, Ispahan, Woody Oud, Million, Heritage Kit) are stock photos. Replace them with your own in `images/products/` and update the paths in `products.json`.
- Products named after other brands are described as "inspired by". The Terms page says they are not affiliated with those brands, but using brand names as product names can still draw trademark complaints and some payment providers refuse such listings. Consider your own names.
- Policy pages are plain-language drafts, not legal advice.
