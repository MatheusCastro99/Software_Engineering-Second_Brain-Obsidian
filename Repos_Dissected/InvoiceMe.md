---
tags:
  - repo-dissection
  - mern
  - express
  - react
  - mongodb
category: Repos_Dissected
related: Repos Dissected Overview, BabyBuddyHelper, HarnessEngineering101, ProdHarnessConfig, REST API, Single Page App
---

# InvoiceMe (Dissection)

[InvoiceMe](https://github.com/MatheusCastro99/InvoiceMe) is a customer and invoice tracking web application for small businesses, built on the **MERN stack** (MongoDB, Express, React, Node.js) with Vite, Tailwind CSS, and MUI. A user keeps customers in one place, builds an invoice for a job with the tax computed for the customer's US state, previews it, saves it, and downloads it as a PDF. It grew out of use by one small business and is now generic. It currently runs **locally only** (the API on port 3000, the frontend on Vite's dev server), at API version 1.26.

It is the **JavaScript example** among the dissected repos and the second project, beside [[BabyBuddyHelper]], that [[HarnessEngineering101]] and [[ProdHarnessConfig]] were extracted from.

## What Problem It Solves

| Problem | How the app answers it |
|---------|------------------------|
| A small business keeps customers in scattered notes | A customer list with pagination, profile pages, create/edit/delete with confirmation |
| The same customer is entered twice in different formats | Phone numbers are normalized to digits, and a unique phone number is enforced in any typed format |
| Invoices are built by hand and tax is miscalculated | The server owns the tax table and every computed figure, in integer cents |
| An old invoice changes when a customer's details change | An invoice stores a **snapshot** of the customer's fields and never references the customer |
| Duplicate invoice numbers | A unique index on the invoice number, plus a client-side warning |
| Clients need something to send | A PDF rendered in the browser |

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite 8 (ES modules), React Router 7, Tailwind 4, MUI (and a leftover `flowbite-react`), axios, `@react-pdf/renderer`, `react-toastify`, SweetAlert2, dayjs |
| API | Node.js 20.19+, Express 5 (CommonJS), Mongoose 9, `express-async-handler`, `cors`, `dotenv` |
| Database | MongoDB (Atlas or local) |
| Tests | Jest 30, Supertest, `mongodb-memory-server` |
| CI | GitHub Actions: Node.js CI (frontend lint and build, API checks, API tests; Node 22 and 24), CodeQL, Dependabot |

## Repository Layout

```text
InvoiceMe/
├── package.json            root scripts only: starts API and frontend together (concurrently, wait-on)
├── NODEAPI/
│   ├── app.js              Express app, no side effects (loads without a database)
│   ├── server.js           bootstrap: env, MongoDB connection, index building, listen
│   ├── routes/             customerRoute, invoiceRoute, taxRoute
│   ├── controllers/        one controller per router
│   ├── models/             customerModel, invoiceModel
│   ├── middlewares/        validationMiddleware, errorMiddleware
│   ├── utils/              validators, money, errors, constants
│   ├── tests/              Jest + Supertest, with setup/
│   ├── API_DOCUMENTATION.md, VersionLog.md, .env.example
├── FRONTEND/
│   └── src/
│       ├── pages/          one file per route
│       ├── components/     tables, cards, the PDF document
│       ├── config/         apiConfig.js
│       └── utils/          phone.js, date.js, money.js
├── Docs/                   README, PRD, Project_Vision, Project_Roadmap
├── Harness_Config/Context/ Architecture_Design, DataFlow, Decisions_Consistency, UI_Guidelines
├── .claude/                the installed harness plus project rules and skills
└── .github/                workflows and dependabot
```

Three npm projects in one repository with **no workspaces**; the root holds only dev scripts.

## The Backend

### `app.js` vs `server.js`

The Express app is built in `app.js`, which has **no side effects on require**: no database connection and no listening port. `server.js` loads the environment, connects to MongoDB, builds the unique indexes (and exits if it cannot), then listens. This split was made in Epic 0 so tests can import `app` directly with Supertest. The CI "API load" check proves `app.js` loads without opening a database.

`app.js` wires CORS (an allow-list of origins; a refused origin is named in the server log only, never in the response), JSON parsing, `/`, `/health`, `/debug/db`, the three routers under `/api/v1/`, a 404 handler, and the error middleware last.

### The One Request Path (ADR-001)

```text
router -> validation middleware (where the route has one)
       -> controller wrapped in express-async-handler
       -> Mongoose model
errors: thrown as AppError subclasses -> errorMiddleware answers
```

| Endpoint group | Routes |
|----------------|--------|
| `/api/v1/customers` | `GET /` (paginated), `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` |
| `/api/v1/invoices` | `GET /`, `POST /`, `DELETE /:id` (no edit yet) |
| `/api/v1/tax` | `POST /rate` (state to rate), `POST /calculate` (cents and rate to tax and total) |

Response shapes are fixed: success is `{ success: true, data, message? }` (lists add `count` or `pagination`); errors are `{ success: false, message, statusCode, errors? }`. Controllers never call `res.status(4xx|5xx)` themselves; they **throw** `ValidationError` (400), `NotFoundError` (404), `ConflictError` (409), `ForbiddenError` (403) and so on from `utils/errors.js`.

### The Error Middleware

`errorMiddleware` maps failures to the right status so a client mistake is never a 500:

| Source | Answer |
|--------|--------|
| Mongoose `CastError` (a malformed `:id`) | 400 |
| Mongoose `ValidationError` | 400, listing only the paths ("Invalid value for x") so submitted values are never echoed |
| Duplicate key (code 11000) | 409 |
| Unexpected error | 500 with a **generic** message; the real message is only logged |

In development it adds the stack. It logs method, path, and the original message for every error. See [[Error Handling]].

### Validation

`utils/validators.js` is the **source of truth** for what a valid customer or invoice is (ADR-003). Notable details:

- **Phone:** accepted in several formats (`(555) 123-4567`, digits, dashes), stored as digits only through a Mongoose `set` and `normalizePhoneNumber`.
- **Company name:** a restrictive pattern and 100 characters at most.
- **Date of service:** must be a `YYYY-MM-DD` string that **survives a UTC round trip**, which refuses `2026-02-30`, `2026-13-01` and years below 100 (where `Date.UTC` silently maps to 1900-1999). Numbers are refused because Mongoose would cast them to dates.
- **Money:** `isValidCents` accepts only a JSON integer of cents, 0 or more. Strings and floats are refused.
- **Quantity:** above 0, at most 2 decimals. **Tax rate:** 0 to 100, at most 3 decimals. Both judged by their shortest text form, so `1e-7` is refused.
- **State:** must exist in the tax table, checked with `Object.hasOwn` so `"constructor"` is not a state.

### Money in Integer Cents (ADR-012)

`utils/money.js` is pure functions with no I/O, using `BigInt` to avoid floating-point error:

```javascript
// quantity (hundredths) x unit price (cents), rounded half-up to a whole cent
const lineTotalCents = (quantity, unitPriceCents) =>
  toSafeNumber((BigInt(quantityToHundredths(quantity)) * BigInt(unitPriceCents) + 50n) / 100n);

// subtotal x rate (thousandths of a percent), rounded half-up once for the whole invoice
const taxCents = (subtotalCents, taxRate) =>
  toSafeNumber((BigInt(subtotalCents) * BigInt(rateToThousandths(taxRate)) + 50000n) / 100000n);
```

Design decisions: quantities become integer hundredths and rates become integer thousandths, so the arithmetic is exact; tax is rounded **once for the whole invoice**, not per line; results that exceed `Number.MAX_SAFE_INTEGER` become a 400 (`AMOUNT_TOO_LARGE`). `computeInvoiceTotals` sums the line totals when there are lines, or uses a sent `subtotalCents` when there are none. The frontend has a mirrored `lineTotalCents` and `formatCents` for **display only**.

### The Server Owns the Totals (ADR-004)

`postInvoice` takes the tax rate from `STATE_TAX_RATES[stateAddress]`, computes every figure, and spreads them over the request body, so **any figure the client sends is ignored**. The tax table is the single source of rates; the frontend asks `/tax/rate` and `/tax/calculate` and never computes the final price itself.

### Models

- **`Customer`**: `companyName`, `phoneNumber` (unique, normalized on set), optional email, contact, address, image, with timestamps.
- **`Invoice`**: a copy of the customer fields (ADR-008), `dateOfService` as a real `Date`, `invoiceNumber`, `lineItems` as an embedded sub-schema, `taxRate`, and `subtotalCents`/`taxCents`/`finalPriceCents` validated as safe integers. A `toJSON` transform answers the date as `YYYY-MM-DD`. The invoice number has a **partial unique index** (only where it is a string) so older rows without a number do not collide.

`server.js` calls `Model.init()` for both models before listening, because a unique index must exist before the API takes requests. See [[Relational vs non-Relational DBs]] and [[Model design considerations]].

## The Frontend

| Route | Page | Purpose |
|-------|------|---------|
| `/` | `HomePage` | Customer list |
| `/create` | `CreatePage` | New customer |
| `/edit/:id` | `EditPage` | Edit a customer |
| `/profilePage/:id` | `ProfilePage` | One customer and their invoices |
| `/invoice` | `InvoicePage` | The invoice form: customer, line items, tax |
| `/pdfPage` | `PdfPage` | Preview, save the invoice, download the PDF |

Notes on how it works:

- **One endpoint list (ADR-002):** every URL is an entry in `API_ENDPOINTS` in `config/apiConfig.js`, built from `VITE_API_BASE_URL`, so a URL written inside a page would ignore the environment setting.
- **Invoice hand-off through router state:** `InvoicePage` navigates to `/pdfPage` with the invoice in `location.state`, and "Edit Invoice" navigates back the same way, so an unsaved invoice survives the round trip.
- **PDF in the browser:** `PdfDocument` is rendered with `@react-pdf/renderer`; downloading the file never calls the API.
- **Utilities mirror the server's rules** (`phone.js`, `date.js`, `money.js`): the date is read from the `YYYY-MM-DD` string without parsing it into a `Date`, avoiding time zone shifts (ADR-013).
- **Toasts** (`react-toastify`) and **alerts** (SweetAlert2) give feedback.

It is a textbook [[Single Page App]] over a [[REST API]]. See also [[Full Stack, Front End, and Back End Development]] and [[Client-Server Architecture]].

## How a Save Moves and Fails (Data Flow)

For a new customer:

1. `CreatePage` runs on-blur checks; invalid fields get a red border and a toast.
2. `axios.post(API_ENDPOINTS.CUSTOMERS.CREATE)`; no answer shows a toast and keeps the form.
3. The router runs `validateCustomerInput` (400 with the list of errors on failure).
4. `postCustomer` normalizes the phone and checks for a duplicate (409).
5. `CustomerModel.create`; a database failure becomes 400, 409, or a generic 500.
6. A 201 shows a success toast and returns to the home page.

For an invoice: `InvoicePage` asks the tax endpoints for the rate and totals, passes the invoice to `PdfPage`, which calls `POST /invoices`; the server validates, computes every figure, and stores the snapshot.

The repo's own data-flow notes record honest mismatches rather than hiding them: the client and server validate with separate rules, and the page shows axios's `error.message` ("Request failed with status code 409") instead of the API's own message.

## Testing

| Piece | Role |
|-------|------|
| `globalSetup` | Starts one in-memory MongoDB for the whole run and exposes its URI |
| `setupFile` | Each Jest worker connects to its **own database** (`test-<workerId>`), empties every collection after each test, silences `console.error`, and passes `os` to the driver to work around Jest's CommonJS sandbox |
| `globalTeardown` | Stops the server |
| `harness.test.js` | A two-test isolation check: a document written in one test must be gone in the next |
| Endpoint suites | `customers`, `invoices`, `tax`, `cors`, `errorMiddleware`, `health`, `service` tests, importing `app.js` directly |

They are **characterization tests** (pin what the API does today, so a later change such as the money migration fails a test instead of shipping unnoticed). A known bug is pinned as `test.failing` asserting the correct answer, and a fix must remove its marker in the same change. No `.env` or database is needed; the MongoDB binary downloads on first install, and CI caches it. Rule (ADR-010): every endpoint has tests, for success and error answers.

## CI and Supply Chain

- **Node.js CI:** a frontend job (`npm ci`, lint with zero warnings, build) and an API job (syntax check, `app.js` load check, tests), each on **Node 22.x and 24.x**. These four job names are the harness's `requiredCiChecks`.
- **CodeQL** code scanning; **Dependabot** weekly for npm and monthly for Actions.
- The repo notes a repo-wide secret scan is planned for the last pass before going live.

## The Decisions Log (ADRs)

`Decisions_Consistency.md` has ADR-001 to ADR-013. Their statuses are unusually informative because several are **pending**, meaning decided but not yet true in the code, and the guardrails skill treats "a pending rule as a target, not a defect":

| ADR | Rule | Status |
|-----|------|--------|
| 001 | Every request takes one path; errors are thrown, answered by `errorMiddleware` | current |
| 002 | Every API URL is defined once in `API_ENDPOINTS` | current |
| 003 | Server validators are the source of truth; the client never accepts what the server rejects | pending (client checks to be aligned) |
| 004 | The server owns the tax rate and final price | current |
| 005 | User-facing messages come from `RESPONSE_MESSAGES` | pending (literals to move) |
| 006 | camelCase files with a role suffix; verb-named handlers; `XModel` exports | current |
| 007 | Configuration and secrets in environment variables; `.env.example` for each project | pending (frontend example created) |
| 008 | An invoice stores a copy of the customer, not a reference | current |
| 009 | Components change the page through React state, never the DOM directly | pending (old direct DOM code to move) |
| 010 | Every endpoint has tests | current |
| 011 | MUI is the component library; no new `flowbite-react` | pending |
| 012 | Money is integer cents in the database and API | pending (old rows convert in #141) |
| 013 | Date of service is a calendar date at UTC midnight, sent as `YYYY-MM-DD` | pending |

## Roadmap

| Epic | Focus | Status |
|------|-------|--------|
| 0 | Automated API tests (split app from server) | concluded |
| 1 | Schema types correction: 4xx not 500, customer integrity, date as a calendar date, unique invoice numbers, money in cents, then migrate data and cut over to `/api/v2` | in progress |
| 2 | Authentication (undecided; must support multiple users) | planned |
| 3 | Dockerization | planned |
| 4 | UI overhaul: green tech palette, finance theme | planned |
| 5 | Last pass before going live: UX, secret scanning, hosting choice (Vercel, AWS, Azure), deployment | planned |

The API version history (`VersionLog.md`) records how the contract evolved from the original June 2024 version through v1.22 error handling, v1.23 customer integrity, v1.24 date of service, v1.25 unique invoice numbers, and v1.26 money in cents, which maps one to one onto the Epic 1 sub-issues.

## The Harness It Carries

Same installed [[ProdHarnessConfig]] as BabyBuddyHelper, configured for a Node project:

| Piece | Project specifics |
|-------|-------------------|
| `.claude/harness.json` | `defaultBranch: master`. `fast`: frontend lint, `node --check server.js`, and the `app.js` load check. `full` adds the frontend build and the API tests. Named checks `api-test` and `api-load` can be a plan's automated observable. `fileTools` lints each edited frontend file with ESLint and syntax-checks each API file with `node --check`. `docmap` links routes and controllers to `API_DOCUMENTATION.md` |
| `.claude/CLAUDE.md` | Repo facts, where things are, the workflow, and standing rules that mirror the ADRs |
| `guardrails-review` skill | A check group per ADR area (request path, frontend API calls, validation, tax and totals, naming, configuration, invoices, frontend state, tests) and "None recorded yet" for known traps |
| `frontend-design` skill | Vendored from the official plugin (Apache-2.0), pinned by source, commit and license in `install.json`, used on UI sub-phases with `UI_Guidelines.md` as its brief |
| `ux-design` skill and `.claude/rules/ui.md` | UI authority and path-scoped essentials |
| `API_DOCUMENTATION.md` | Listed in the harness `docs` globs so the docs gate watches it |

In the `ProdHarnessConfig` results InvoiceMe supplied most of the D24 Standard-tier issues (median about USD 6 per issue), which is why it appears as `projects/InvoiceMe/` in that repo.

## Takeaways to Reuse

- Split `app` from `server` so the app imports without side effects; tests then need no running process.
- Give every error one class with a status code and let one middleware shape every answer; never echo user input in a validation error.
- Store money as integer cents and do tax math with `BigInt` and integer rates; round once per invoice.
- Make the server the only place totals are computed, and ignore client-supplied figures.
- Snapshot the customer into the invoice so history cannot be rewritten.
- Build unique indexes before the server accepts traffic, and make them partial when old data lacks the field.
- Isolate each Jest worker with its own database on one in-memory server.
- Mark an ADR **pending** instead of pretending a target is already true.

## Related Concepts

- [[Repos Dissected Overview]] - How the five dissected repos fit together
- [[BabyBuddyHelper]] - The .NET sibling project built with the same harness
- [[HarnessEngineering101]] - Uses this app as its second worked example
- [[ProdHarnessConfig]] - The harness installed here
- [[REST API]] - Versioned resource endpoints and response shapes
- [[Single Page App]] - The React frontend
- [[Serializations]] - JSON contracts, cents, and date strings
- [[Error Handling]] - Error classes and one error middleware
- [[Relational vs non-Relational DBs]] - Why a document store fits the snapshot invoice
- [[CI-CD Pipeline]] - The required checks
- [[Server-Side vs Client-side operations]] - Where totals and validation must live
