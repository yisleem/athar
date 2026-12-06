# Athar store: accounts, reviews, orders and admin (design)

Date: 2026-12-06
Status: draft, waiting for owner approval

## 1. Intent and why

Athar (https://yisleem.github.io/athar/) is a static, bilingual (Arabic RTL default / English) perfume page on GitHub Pages. It has 4 products, hard-coded in `site/js/products.js`, and a WhatsApp order button that is currently hidden because no number is set.

The owner wants the page to work as a small real store:
- Customers can **order online** and **leave reviews**.
- The owner gets an **admin page** to moderate reviews, manage orders, and **change prices and run sales without editing code**.
- The data (users, reviews, orders, products) is kept in a database.

It is also a learning project. After the live store works, the same database will be run in Kubernetes on the owner's Mac (a separate phase, out of scope here).

## 2. Goals

1. Customer **sign up / log in** with email + password (bilingual page matching the current style).
2. **Reviews:** a logged-in customer can leave a 1–5 star rating and a comment on a product. Reviews are **hidden until admin approves them**. Approved reviews show on the product card or detail view with the average rating.
3. **Cart + guest checkout:** anyone (logged in or not) can add products to a cart and place an order with name, phone, city/address and quantities. The order is saved to the database and the customer sees a confirmation with the order number ("we will contact you to confirm"). Payment is arranged offline (cash on delivery or bank transfer), outside the site.
4. **Admin page** (`admin.html`), usable only by the owner's account, with 3 tabs:
   - **Reviews:** pending first. Approve, edit text, delete.
   - **Orders:** list with customer name, phone, address, items, total and date. Status: `new` → `confirmed` → `delivered`, or `cancelled`.
   - **Products:** edit price, set or clear a sale (old price shown crossed out), hide or show a product.
5. The public site reads products and prices from the database, so admin changes appear without a code change or a redeploy.

## 3. Non-goals (this round)

- Card or online payment (Moyasar or Tap later, needs a CR and a merchant account).
- WhatsApp ordering or contact (the owner has no business number yet; no personal number may appear on the site).
- SMS/phone OTP login, email notifications to customers.
- Adding new products or uploading photos from admin. Photos stay in `site/photos/`, and a product row stores the image path.
- Order alerts to the owner (a Telegram bot is a possible later add-on).
- Running the database in Kubernetes on the Mac (phase 2, separate project).

## 4. Anti-goals (a failure even if it "works")

- Any customer can read other customers' orders, phones or addresses.
- A non-admin can approve or delete reviews, change prices or change order status, including by calling the API directly from the browser console.
- Any secret (database password, Supabase `service_role` key) committed to the repo or shipped to the browser.
- Anything that costs money.
- The page stops working well in Arabic/RTL or on mobile, or loses its current look.
- The owner's personal phone number is published.

## 5. Constraints

- Hosting stays **GitHub Pages** (static). The existing `deploy.yml` publishes `site/` on push to `main`. No server of our own.
- **Free only.**
- Plain HTML/CSS/JS, no build step, no framework. This matches the existing code (`app.js` is vanilla JS). The Supabase JS client is loaded from a CDN `<script>` with a pinned version.
- Keep the existing look (`style.css`, fonts, gold/brand colors) and the AR/EN toggle (`TEXT` dictionary in `app.js`, `data-i18n` attributes). All new UI text has AR and EN.
- The owner is learning. Changes are done in small steps, on a feature branch (never pushed straight to `main`, never force-pushed), and the owner approves each push. The SQL should be readable; the owner knows SQL well.
- The Docker/nginx image (`Dockerfile`) must keep working. It just serves `site/`.

## 6. Approaches considered

**Backend:**
- **A. Supabase (hosted Postgres + Auth + Row Level Security), free tier: chosen.** No server to run; works from a static site. Login is built in. Row Level Security (RLS) enforces "only admin may…" inside the database, so the browser cannot bypass it. It is Postgres, so the same schema runs later in local Kubernetes.
- B. Firebase: free and similar, but NoSQL (no SQL), and it does not carry over to the Postgres-in-Kubernetes learning phase.
- C. Own backend (Flask + DB): needs always-on hosting (costs money or is unreliable on a laptop); the Mac cannot serve the public site.

**Database engine:** Postgres over MySQL, because Supabase is Postgres and RLS is built in.

**Learning path (owner picked option 2):** live store on Supabase first; later, a separate phase runs the same schema in Kubernetes (Colima) on the Mac. Doing both at once was rejected because it mixes app bugs with cluster bugs.

**Ordering (owner picked option 1, then dropped WhatsApp):** orders are saved in the DB and confirmed by the owner offline. Real card payment was rejected for now (needs a CR and a merchant account, plus fees).

**Login for ordering:** guest checkout allowed; login only required to review (owner agreed). Stops fake reviews without losing buyers.

**Prices:** move products into the DB and edit them from admin (owner's request), instead of editing `products.js`.

## 7. Decided design

### Data (Postgres in Supabase)

- `products`: id, slug, name, image (path such as `photos/athar-coko.jpg`), size (e.g. `50 ml`), price (numeric, SAR), old_price (nullable; set = on sale), is_visible (bool), sort_order, updated_at. Seeded with the 4 current products from `products.js` (all 50 SAR, 50 ml).
- `profiles`: id (= auth user id), display_name, is_admin (bool, default false), created_at. Created automatically when a user signs up.
- `reviews`: id, product_id, user_id, rating (1–5), comment, status (`pending` | `approved`), created_at, updated_at.
- `orders`: id (human-friendly number shown to the customer), customer_name, phone, city, address, notes, status (`new` | `confirmed` | `delivered` | `cancelled`), total, user_id (nullable for guests), created_at.
- `order_items`: order_id, product_id, product_name, unit_price, quantity. Name and price are copied at order time so later price changes don't rewrite history.

### Who can do what (enforced by RLS, not by the page)

| Action | Anonymous | Customer | Admin |
|---|---|---|---|
| Read visible products | yes | yes | yes (incl. hidden) |
| Edit products/prices/sales | no | no | yes |
| Read approved reviews | yes | yes | yes (incl. pending) |
| Create review | no | yes (own, starts pending) | yes |
| Approve / edit / delete review | no | no | yes |
| Place order | yes | yes | yes |
| Read orders | no | no | yes |
| Change order status | no | no | yes |
| Make someone admin | no | no | only via the Supabase dashboard/SQL |

The order total and item prices must be computed **in the database** from current product prices (e.g. a `place_order` Postgres function), not trusted from the browser.

Customers cannot read orders at all this round, including their own (no order-history page). After placing an order they only see the confirmation with the order number. *(Builder-check call: simplest and safest for the top anti-goal; order history can come later.)*

### Accounts and reviews rules *(builder-check calls)*

- Email confirmation **on** at sign-up (keeps throwaway accounts down, which is the reason reviews need login). **Forgot password** is included. Both use Supabase's free built-in email sender, which allows only a few emails per hour. That is enough for a small store; a free external sender is a later fix if needed. Redirect URLs are set for `https://yisleem.github.io/athar/` and `http://localhost:8080` (Docker).
- **One review per customer per product** (unique constraint). A customer cannot edit their own review; they can delete it and write a new one, which starts as `pending` again.
- A published review shows the reviewer's **display name** (first name, entered at sign-up), copied onto the review row, so `profiles` stays private.
- No "must have bought it" rule (guest orders cannot be linked to accounts).

Admin flag: the owner signs up normally, then sets `is_admin = true` on their own profile once, in the Supabase SQL editor. A user cannot change their own `is_admin`.

### Pages

- `index.html` (existing): products loaded from the DB; cart icon in the header; "Add to cart" replaces the hidden WhatsApp button; stars + approved reviews per product; "Write a review" (prompts login if logged out); Login / account link in the header.
- `login.html`: sign up / log in / log out; bilingual.
- Checkout (a modal or `checkout.html`, builder's call): cart contents, quantity edit, form (name, phone, city, address, notes), **Place order** → confirmation with order number.
- `admin.html`: Reviews / Orders / Products tabs. Non-admins who open it see "not authorized" and get no data.

### Config

- The Supabase project URL and the **anon (public) key** live in one small JS config file in `site/`. The anon key is designed to be public; security comes from RLS. The `service_role` key and DB password never go in the repo.
- SQL is kept in the repo as numbered files under `supabase/`. **Plain-Postgres parts** (tables, `place_order` function, seed) are in separate files from the **Supabase-only parts** (`auth.uid()`, roles, RLS policies, sign-up trigger), so phase 2 can run the plain parts on ordinary Postgres in Kubernetes. *(Builder-check call.)*
- If the database can't be reached (e.g. paused), the site falls back to showing products from `products.js` with ordering and reviews turned off and a short notice. *(Builder-check call.)*

## 8. Left to the builder

- Exact UI layout of the cart, checkout and admin tabs, within the current visual style.
- Whether checkout is a modal or its own page; where reviews show (card vs. a detail popup).
- Cart storage (localStorage is fine).
- Phone validation format (Saudi mobile `05xxxxxxxx` is the expected input).
- Basic spam limits on guest orders (e.g. field length limits, max quantity per item).
- Step order and tests, with each step small enough to explain to the owner.

## 9. Owner actions needed

1. Create a free Supabase project named `athar` (region close to KSA), keep the DB password private.
2. Share the project URL and anon key (public by design) when asked.
3. After first sign-up, mark own account as admin (guided).
