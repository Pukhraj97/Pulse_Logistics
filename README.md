# ♻️ Pulse Logistics

### Hyper-local bottle collection, built around Berlin's Pfand ecosystem.

Pulse Logistics is a bilingual bottle-pickup and reverse-logistics web application prototype. It connects customers who request bottle collection with drivers who can receive, accept and complete pickup requests through a coordinated digital workflow.

The project includes more than a customer-facing interface: it has a driver portal, a Node.js JSON REST API, persistent SQLite order storage, dispatch logic and a Playwright system-test suite.

> **Project status:** Working local prototype for demonstration and engineering evaluation. It is not a production-ready commercial dispatch or payment service.

## At a glance

| Area | Implementation |
|---|---|
| Product | Customer bottle-pickup flow and driver portal |
| Languages | English and German interfaces |
| Container categories | PET, beer, water and aluminium cans |
| Backend | Node.js JSON REST API |
| Persistence | SQLite using `sql.js` |
| Driver dispatch | Online presence, persisted offers and 60-second acceptance window |
| Directions | Google Maps pickup links |
| Address suggestions | Optional HERE API integration |
| Automated testing | Playwright with TypeScript |
| Browser/device projects | Chromium, mobile Chromium, Firefox, WebKit and iPhone WebKit |

## Product overview

Pulse Logistics models a simple collection journey from customer request through driver fulfilment.

### Customer application

- Switch between English and German.
- Select bottle categories and quantities using the quantity controls.
- Choose an available hourly pickup slot.
- Enter contact, pickup-address and payout details.
- Use optional HERE-powered German address suggestions, with manual address entry as a fallback.
- Submit a pickup request and review previous orders.

### Driver application

- Sign in to the local demonstration driver account.
- Switch online or offline to manage availability.
- Receive pickup offers for new orders while online.
- Accept an offer within its 60-second acceptance window.
- Open pickup directions in Google Maps.
- Complete an active pickup and review completed or missed offers.
- Retain the active accepted order across page reloads and subsequent logins.

## Screenshots

The screenshots below show the two mobile application experiences. Customer-entered form values have been cleared for privacy before publishing.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/consumer-app.png" alt="Pulse Logistics customer application showing the pickup address form" width="320" />
      <br /><strong>Consumer application</strong>
      <br /><sub>Bilingual pickup request and address-entry flow.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/driver-app.png" alt="Pulse Logistics driver dashboard showing online availability" width="320" />
      <br /><strong>Driver application</strong>
      <br /><sub>Driver availability and incoming pickup-request dashboard.</sub>
    </td>
  </tr>
</table>

## How the system fits together

```mermaid
flowchart TD
    C[Consumer web app]
    D[Driver web app]
    H[Optional HERE address suggestions]
    API[Node.js server and JSON REST API]
    DB[(SQLite database)]
    GM[Google Maps directions]

    C --> API
    D --> API
    C -. Optional address lookup .-> H
    API --> DB
    D -. Opens pickup route .-> GM
```

The server persists orders and driver offers in SQLite. The Driver app polls the driver-status endpoint every three seconds while open. Existing offers are kept stable when the underlying offer data has not changed, so ordinary polling does not unnecessarily disrupt hover, focus or click interactions.

## Technology

| Layer | Technologies / capabilities |
|---|---|
| Server | Node.js |
| API | JSON REST endpoints, server-side validation, HTTP status semantics |
| Data | SQLite, `sql.js` |
| Browser automation | Playwright, TypeScript |
| Browser coverage | Chromium, Firefox, WebKit and mobile configurations |
| External integrations | HERE address suggestions, Google Maps directions links |
| Reliability | UUID idempotency keys, persistent order and offer state |
| Application safeguards | Driver bearer tokens, hashed token storage, Host and origin restrictions |

## Run locally

### Requirements

- Node.js and npm.
- Playwright browser binaries for the full system-test suite. They can be installed using the command in the testing section below.

### Install dependencies

```bash
npm install
```

### Optional: configure HERE address suggestions

Set `HERE_API_KEY` before starting the application to enable address suggestions in the Consumer app. Suggestions are requested after the user enters three characters. Manual address entry remains available if the key is not configured or the service is unavailable.

**macOS / Linux**

```bash
export HERE_API_KEY="your_here_api_key"
```

**Windows PowerShell**

```powershell
$env:HERE_API_KEY = "your_here_api_key"
```

### Start the application

```bash
npm start
```

Open the following local routes:

| Application | URL | Purpose |
|---|---|---|
| Consumer | [http://localhost:4174](http://localhost:4174) | Create a bottle-pickup request |
| Order history | [http://localhost:4174/orders](http://localhost:4174/orders) | Review saved orders |
| Driver | [http://localhost:4174/driver](http://localhost:4174/driver) | Receive and manage pickup offers |
| Health | [http://localhost:4174/health](http://localhost:4174/health) | Check whether the HTTP server is responding |

The `/orders` page is available directly and is not linked from the Consumer app. It displays the customer name, order reference, pickup time, items, refund total and status; it does not display phone numbers or street addresses.

### Local driver demonstration account

```text
Username: James
Password: genius
```

These are fixed demonstration credentials, not production authentication. Anyone with access to the local demo can sign in as this driver. Do not reuse these credentials in a deployed environment.

## Configuration and local data

| Variable | Purpose | Default / behaviour |
|---|---|---|
| `HERE_API_KEY` | Enables HERE address suggestions in the Consumer app | Optional; manual address entry remains available |
| `PORT` | Changes the HTTP server port | `4174` |
| `PULSE_DB_PATH` | Selects the SQLite database file | `app/data/pickup-orders.sqlite` |

The `app/data` directory and database are created on first start. Orders persist across server restarts. The project uses `sql.js` and does not require Docker or a separate database server.

## Order and dispatch workflow

1. A customer selects one or more bottle categories, quantities and an available pickup slot.
2. The Consumer app submits the request to `POST /api/orders`.
3. The server validates the request and persists the order.
4. Online drivers without an active accepted order receive persisted offers.
5. Each offer has a 60-second acceptance window.
6. The first eligible driver to accept wins; competing acceptance attempts become unavailable.
7. The driver completes the active pickup, after which the driver can accept another order.

The Driver app polls `GET /api/drivers/driverStatus` every three seconds while open. An accepted active order remains visible in the Driver app after reload. Offers not accepted before their acceptance window expires are recorded as missed offers.

## API overview

All API responses use JSON.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/orders` | Validate and create a pickup order; initiate dispatch |
| `GET` | `/api/orders` | Retrieve order history without street, phone or IBAN fields |
| `GET` | `/api/orders/{id}` | Retrieve an order receipt without customer contact or IBAN details |
| `POST` | `/api/drivers/login` | Authenticate the demonstration driver and issue a bearer token |
| `POST` | `/api/drivers/logout` | Revoke the driver's token, switch offline and expire outstanding offers |
| `GET` | `/api/drivers/driverStatus` | Retrieve presence, pending offers, active order and driver history |
| `PATCH` | `/api/drivers/driverStatus/presence` | Change driver online/offline state |
| `POST` | `/api/drivers/driverStatus/pendingOrders/{orderId}/accept` | Accept a pending pickup offer |
| `POST` | `/api/drivers/driverStatus/orders/{orderId}/complete` | Complete the driver's active pickup |
| `GET` | `/health` | Return HTTP server status |

### Example order request

The API requires a UUID `Idempotency-Key` for order creation.

```http
POST /api/orders
Content-Type: application/json
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
```

```json
{
  "customer": {
    "firstName": "Alex",
    "lastName": "Example",
    "street": "Example Street 1",
    "zipCode": "10115",
    "phone": "+49 151 00000000",
    "iban": "DE89370400440532013000"
  },
  "pickupTimeSlot": "10:00-11:00",
  "items": [
    { "type": "pet", "quantity": 2 }
  ]
}
```

Use synthetic demonstration values only. Do not enter real financial or personal information into a local demo deployment.

### API behaviour and validation

- A new order returns `201`.
- Retrying with the same idempotency key and the same payload returns the existing order with `200`.
- Reusing an idempotency key with different order data returns `409`.
- New orders receive a four-digit reference between `1000` and `9999`. The prototype has 9,000 possible references and stops creating new orders if all references are in use.
- Names accept Unicode letters and combining marks, with spaces, apostrophes or hyphens, and are limited to 100 characters.
- Street addresses are required, limited to 200 characters and reject control or formatting characters.
- ZIP codes must contain exactly five digits.
- Phone numbers must contain 6–32 allowed characters and at least six digits.
- IBAN input must contain 15–34 characters and cannot contain spaces.
- Pickup time must match one of the offered hourly slots from 10:00 to 19:00.
- An order must contain 1–4 distinct categories (`pet`, `beer`, `water` or `can`), with a quantity of 1–50 per category.
- The API enforces these rules independently of browser-side validation.

The API also applies explicit error handling: invalid JSON or order fields return `400`; request bodies over 16 KiB return `413`; unsupported methods return `405`; unknown orders return `404`; unauthenticated driver requests return `401`; expired or already assigned offers return `409`; and database errors return `503`.

`GET /health` returns `{"status":"ok"}` when the HTTP server is responding. It does **not** check database readiness.

## Quality engineering & automated testing

The project includes a Playwright system-test suite in `tests/pulse-orders.spec.ts`.

```bash
npm test
```

The suite currently contains **39 test cases** across five browser/device projects, resulting in **195 test executions** when the full matrix runs:

- Desktop Chromium
- Mobile Chromium
- Firefox
- Desktop WebKit
- iPhone WebKit

### Coverage areas

| Area | Example scenarios covered |
|---|---|
| Consumer experience | Order creation, quantity controls, category selection, language switching and pickup details |
| Form and address behaviour | Address suggestions, field population, validation and confirmation flows |
| Responsive behaviour | Narrow-screen layouts, split address fields and touch interactions |
| API and validation | Invalid payloads, malformed requests, HTTP methods and validation boundaries |
| Reliability | Idempotency, persistence and behaviour across server restarts |
| Privacy and security boundaries | Order-history data exposure, local Host restrictions and cross-origin request rejection |
| Driver workflows | Login/logout, online dispatch, offer expiry, acceptance, active-order limits, completion and missed offers |

The test runner starts the application on a free local port and uses `test-results/pulse-orders.sqlite`, separate from the normal local order database.

Install browser binaries if needed:

```bash
npx playwright install chromium firefox webkit
```

Open the generated HTML report after a run:

```bash
npm run test:report
```

## Security, privacy and prototype limitations

Security and data-handling behaviour are implemented for a **local demonstration**, not as a claim of production readiness.

- The server binds to loopback (`127.0.0.1`).
- Requests are restricted to `localhost` or `127.0.0.1` Host values, and cross-origin API requests are rejected.
- Driver API tokens are random and stored hashed in the local database.
- Customer street, phone and IBAN fields are not returned by the order-history or Driver APIs described above.
- Customer IBANs are stored in the local SQLite database for the prototype's payout workflow. The database is **not encrypted at rest**.
- Driver demo credentials are fixed and are not identity-verified.
- The application does not implement production driver onboarding or a production payout/payment integration.
- The prototype does not include the deployment protections required for an internet-facing service.

**Do not use real financial or personal data. Do not expose this local demo to other machines or the public internet.** A production deployment would require, at minimum, real driver onboarding and per-driver authorization, HTTPS, secure secret management, appropriate database protection, deployment hardening and a reviewed operational security model.

## AI-assisted development

Microsoft Copilot AI was used as a development assistant during the creation of this prototype. AI assistance supported implementation work; the project also includes explicit validation rules and an automated Playwright system-test suite to verify important application workflows.

## About the author

**Pukhraj Singh Grewal** — Software Development Engineer in Test (SDET), focused on software quality, test automation and reliable application workflows.

- [LinkedIn](https://www.linkedin.com/in/pukhraj-singh-grewal-a0445b102/)
- [GitHub](https://github.com/Pukhraj97)

---

*Pulse Logistics is an independent prototype created to explore a local bottle-collection workflow and demonstrate product engineering and quality engineering practices.*
