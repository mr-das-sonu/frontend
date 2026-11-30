# Royal Bites — Restaurant Website

A static, customer-facing restaurant website built with HTML, CSS, and vanilla JavaScript. It includes a sample menu, a LocalStorage cart, and a checkout flow prepared for a future Node.js + Express API.

## Pages

- `index.html` — Home
- `pages/menu.html` — Menu, search, and category filters
- `pages/food-details.html` — Product details and quantity selection
- `pages/cart.html` — Cart management and totals
- `pages/checkout.html` — Customer details and API-backed order submission
- `pages/about.html` — Restaurant story
- `pages/order-success.html` — Displays only an order response recorded after server confirmation

## Run locally

Open the project through a local static web server (for example, VS Code Live Server). This avoids browser restrictions that can affect local file URLs. No build step or package installation is required.

## Menu and backend configuration

The sample catalog is in `js/api.js`. With `API_BASE_URL` left blank in `js/config.js`, product and category browsing uses this sample catalog. To connect a backend, set `API_BASE_URL` to its base URL. The frontend then calls:

- `GET /api/products`
- `GET /api/categories`
- `GET /api/products/:id`
- `POST /api/orders`

The order request sends customer details, `payment_method`, and product IDs with quantities. The backend must validate availability, calculate authoritative prices and totals, create the order transactionally, and return a confirmed order object with an `id` (or `order_id`), `total_amount`, and (for the full confirmation summary) an `items` array. The frontend does not send prices as trusted order data and does not create a success page when no server confirmation is received.

`DELIVERY_CHARGE` in `js/config.js` is a frontend display estimate only. Configure the matching delivery-charge rules and final calculations on the backend before taking real orders.

## Images and fonts

Food and restaurant photography is loaded from Unsplash URLs, and the typefaces are loaded from Google Fonts. An internet connection is needed for those remote assets.
