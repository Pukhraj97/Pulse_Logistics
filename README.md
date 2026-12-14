# Pulse Logistics

Local bottle-pickup website, JSON API, and SQLite-backed order history.

## Run locally

From the project directory:

```powershell
npm install
npm start
```

Set `HERE_API_KEY` before `npm start` to enable German address suggestions in the Consumer app. Suggestions are requested after three characters and the existing manual address entry remains available when the key is not configured or the service is unavailable.

Open <http://localhost:4174>. The main page supports English and German; add bottle categories with the `−`/`+` controls, then enter customer details and choose a pickup time to submit an order. The quantity display is read-only and cannot be typed into or text-selected. Clicking the `✕` beside a cart item opens a localized confirmation dialog; the item is removed only after confirmation.

Orders are stored in `app/data/pickup-orders.sqlite`. The database and `app/data` directory are created on first start, and orders persist across server restarts. The app uses `sql.js` and does not require Docker or a separate database server. Set `PORT` to change the listening port, or `PULSE_DB_PATH` to select a different database file.

Open <http://localhost:4174/orders> to view the local order history. It displays the customer name, order reference, pickup time, items, refund total, and status; it does not display phone numbers or street addresses. Use **Refresh** to reload the list. The history page is available directly at `/orders` and is not linked from the main page.

Open <http://localhost:4174/driver> for the Driver app. Use the **EN / DE** toggle to switch the interface between English and German. Sign in with the local demo credentials **James** / **genius**; the password stays masked with no show/hide control. Switch online to receive orders created while online. Each offer has a 60-second countdown, an accept action, and a Google Maps pickup link. Completing an active pickup and logging out require confirmation. The dashboard polls for updates every three seconds, while unchanged offers remain in place so hover, focus, and click interactions are not disrupted.

## API

All API responses use JSON. Example order request:

```http
POST /api/orders
Content-Type: application/json
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324

{
  "customer": {
    "firstName": "Alex",
    "lastName": "Example",
    "street": "Main Street 1",
    "zipCode": "10115",
    "phone": "+49 151 12345678",
    "iban": "DE89370400440532013000"
  },
  "pickupTimeSlot": "10:00-11:00",
  "items": [{ "type": "pet", "quantity": 2 }]
}
```

- `POST /api/orders` validates and saves every customer field, including the IBAN, plus the pickup slot and bottle items. It requires a UUID `Idempotency-Key`. A new order returns `201`; a retry with the same key and payload returns the existing order with `200`; using that key with different order data returns `409`.
- Each new order receives a unique four-digit reference from `1000` to `9999`. Since only 9,000 references are available, creating new orders will stop with an explicit error if they are all in use.
- `GET /api/orders` returns order history without street, phone, or IBAN.
- `GET /api/orders/{id}` returns an order receipt without customer contact or IBAN details.
- `POST /api/drivers/login` accepts `{ "username": "James", "password": "genius" }` and returns the demo driver's profile plus a bearer token.
- `POST /api/drivers/logout` revokes the authenticated driver's token, switches them offline, and expires their outstanding offers. Any active order remains assigned and is available after the next login.
- `GET /api/drivers/driverStatus` returns the authenticated driver's online state, pending orders, completed accepted-order history (`acceptedOrders`), timed-out requests (`missedOrders`), and any active order. An active accepted order stays visible in the Driver app until completed, including after reload.
- `PATCH /api/drivers/driverStatus/presence` accepts `{ "online": true }` or `{ "online": false }`. Going offline expires outstanding requests; requests whose acceptance window has already run out are retained in `missedOrders`.
- `POST /api/drivers/driverStatus/pendingOrders/{orderId}/accept` accepts a pending order. The first online driver to accept wins; competing requests become unavailable. A driver with an active accepted order cannot accept another one.
- `POST /api/drivers/driverStatus/orders/{orderId}/complete` marks the driver's active order complete, adding it to `acceptedOrders` and freeing the driver to accept another request.
- `missedOrders` contains requests not accepted before their 60-second window expired. Entries include the missed time, pickup details, and Google Maps URL.
- When a new order is created, `POST /api/orders` creates persisted offers for online drivers who do not already have an active order and includes `dispatch.notifiedDrivers` in its `201` response. The Driver app polls `GET /api/drivers/driverStatus` every three seconds while open. Pending and active orders include the Consumer's name and pickup address with an encoded Google Maps directions URL; phone numbers and IBANs are not included.
- `GET /health` returns `{"status":"ok"}` when the HTTP server is responding. It does not check database readiness.

Invalid JSON or order fields return `400`; request bodies over 16 KiB return `413`; unsupported API methods return `405`; unknown orders return `404`; unauthenticated driver requests return `401`; an expired or already assigned offer returns `409`; and database errors return `503`.

Names accept Unicode letters and combining marks, separated by spaces, apostrophes, or hyphens, and are limited to 100 characters. Street addresses are required, limited to 200 characters, and cannot contain control or formatting characters. ZIP codes must contain exactly five digits. Phone numbers must contain 6–32 allowed characters and at least six digits. IBANs must contain 15–34 characters in the format shown by the form; spaces are not accepted. Pickup time must be one of the offered hourly slots from 10:00–19:00. Orders must include 1–4 distinct bottle categories (`pet`, `beer`, `water`, or `can`), with a quantity of 1–50 per category. The API validates these rules independently of browser validation.

The server binds to loopback (`127.0.0.1`), accepts only `localhost` or `127.0.0.1` Host values, and rejects cross-origin API requests. Customer IBANs are stored in the local SQLite database for payout handling but are not returned by the order-history or Driver APIs. The demo does not encrypt the database at rest; do not use real financial data in production. Driver API tokens are random and stored hashed in the local database. The fixed demo credentials are not identity-verified and are not suitable for production; anyone able to access the demo can sign in as James. This is a local-use demo, not a production dispatch service; do not expose it to other machines without real driver onboarding, per-driver authorization, HTTPS, and deployment protections.

## System tests

```powershell
npm test
```

This runs the complete Playwright system suite in `tests/pulse-orders.spec.ts`. The runner starts the application on a free local port and uses `test-results/pulse-orders.sqlite`, separate from the normal order database. It runs in desktop Chromium, mobile Chromium, Firefox, desktop WebKit, and iPhone WebKit.

The suite currently has 39 test cases across those five browser projects (195 total test executions).

The suite covers Consumer order creation and input validation, language switching, read-only quantity controls and cart limits (1–50 per category), confirmation and payment text, order history and privacy, API error handling, idempotency and local-origin protections, and Driver login/logout, online dispatch, countdown expiry, acceptance, active-order limits, completion confirmation, missed orders, and persistence across server restarts.

Install browser binaries if needed:

```powershell
npx playwright install chromium firefox webkit
```

After a test run, open the generated HTML report with:

```powershell
npm run test:report
```
