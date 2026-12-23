# LUXGLORY — GitHub Pages Website

A luxury gold, silver, black and white responsive multi-page storefront using HTML, CSS and vanilla JavaScript.

## Included pages
- `index.html` — Home
- `shop.html` — All products, search and sorting
- `categories.html` — Category directory
- `fashion.html`, `electronics.html`, `footwear.html`, `beauty.html`, `home-living.html` — Category pages
- `about.html`, `contact.html`, `cart.html`

## Android / GitHub upload
1. Download and extract `LUXGLORY.zip` on your Android phone.
2. Open your GitHub repository in Chrome and sign in.
3. Open the repository, tap **Add file → Upload files**.
4. Upload all files and folders from the extracted `LUXGLORY` folder. Keep `index.html`, `style.css`, `script.js`, `products.js` at the repository root (not inside another nested folder).
5. Commit the upload.
6. In the repository, open **Settings → Pages**.
7. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
8. Wait for the GitHub Pages deployment, then open `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Change products
Edit `products.js`. Each product has an `id`, `name`, `category`, `price`, `oldPrice`, `emoji`, `image` and `description`.
- Prices are in INR.
- To use a product photo, set `image` to a publicly accessible HTTPS image URL, or upload your image into `assets/images/` and use a relative path such as `assets/images/tshirt.jpg`.
- Keep product IDs unique.
- Add category names exactly as used by the category pages.

## WhatsApp and UPI
Current settings in `script.js` and `cart.html`:
- WhatsApp: `918308652628`
- UPI ID: `8308652628@yespop`

Replace these if needed. UPI payment opens a UPI app with the displayed subtotal. It does not verify payment or confirm an order automatically. Confirm availability, delivery fee and final amount with the customer before payment.

## Important before launch
- The sample catalogue and prices are placeholders. Replace them with real products, accurate prices, stock and genuine product images.
- `hello@luxglory.example` is a placeholder contact email; replace it if you do not own that mailbox.
- This is a front-end static site. It has no server-side admin dashboard, customer accounts, inventory database, payment gateway verification or order database.
- Test the WhatsApp link, UPI deep link and all pages on your phone before sharing the store.


## Brand theme
The storefront uses a luxury palette: black typography and surfaces, warm gold accents, silver-grey borders and clean white backgrounds.
