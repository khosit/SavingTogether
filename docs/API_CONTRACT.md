# SaveTogether API contract

This contract describes the HTTP API called by the SaveTogether web client. The repository contains the React client and its API wrapper, but not the backend implementation. Request paths and request bodies below are taken directly from the client. Response fields are documented from the fields the client reads and should be confirmed against the backend before treating them as authoritative.

The machine-readable companion is [`openapi.yaml`](./openapi.yaml) (OpenAPI 3.0.3).

## Base URL and transport

- The client sends requests to `/api` on the current origin by default.
- Netlify rewrites `/api/*` to `https://superkong.bsite.net/api/:splat`.
- `VITE_API_BASE_URL` can override the base URL for direct backend access in local development.
- Requests with JSON bodies use `Content-Type: application/json`.
- Successful `204 No Content` responses are supported. Other successful responses are parsed as JSON.
- On non-2xx responses, the client displays `detail`, then `title`, then `Request failed (<status>)` from the response body.
- The frontend sends no bearer token or other authentication header. User identity is supplied as a `userKey` path or body field; the API must apply authorization and privacy controls appropriate to that model.

## Conventions

- Monetary values are JSON numbers in Malaysian ringgit (MYR), not integer sen.
- Dates use `YYYY-MM-DD`; expense timestamps should be ISO 8601 date-time strings.
- `userKey` is a URL path parameter and must be URL-encoded by clients.
- No pagination or sorting parameters are currently sent by the client.

## Endpoints

| Method | Path | Purpose | Success response expected by client |
| --- | --- | --- | --- |
| GET | `/Categories` | List expense categories | Array of category objects |
| POST | `/Users` | Create a profile | User object |
| GET | `/Users/{userKey}` | Load a profile / sign in | User object |
| PUT | `/Users/{userKey}` | Replace editable profile fields | User object |
| GET | `/users/{userKey}/records` | List available daily records | Array of daily records |
| GET | `/users/{userKey}/records/today` | Load today's record | Daily record |
| GET | `/users/{userKey}/records/{date}` | Load a date's record | Daily record |
| POST | `/users/{userKey}/expenses` | Add an expense for today | Implementation-defined JSON; client reloads today's record |
| DELETE | `/users/{userKey}/expenses/{expenseId}` | Delete an expense | `204 No Content` is supported |
| GET | `/users/{userKey}/stats/streak` | Load a savings streak | JSON response not currently consumed by the client |
| GET | `/Couple/{userKey}` | Read couple membership | Couple object or empty/unlinked result |
| POST | `/Couple/link` | Join or create a couple-code link | Couple object |
| DELETE | `/Couple/unlink/{userKey}` | Remove the current user's couple link | `204 No Content` is supported |
| GET | `/Couple/dashboard/{userKey}` | Read the couple's daily summary | Couple dashboard object |

The backend is hosted behind a proxy that preserves route casing. Keep the casing shown above when implementing or verifying these routes.

## Request bodies

### Create or replace a user

`POST /Users` includes `userKey`; `PUT /Users/{userKey}` omits it and sends the same profile fields.

```json
{
  "userKey": "ALEX001",
  "name": "Alex",
  "monthlyIncome": 5000,
  "fixedExpenses": 1500,
  "savingAmount": 2250,
  "avatar": "🙂"
}
```

`savingAmount` is a monthly amount derived by the client from monthly income and savings rate. The savings rate itself is not sent. The UI expects the user response to include `dailyBudget`; its displayed rate is calculated as `savingAmount / monthlyIncome * 100` (or 45 when income is zero).

### Add an expense

`POST /users/{userKey}/expenses` sends:

```json
{
  "amount": 15,
  "category": "food",
  "note": "Lunch"
}
```

The client refreshes today's record after adding an expense, so it does not rely on a particular response body from this POST.

### Link a couple

`POST /Couple/link` sends:

```json
{
  "coupleCode": "ALEX&SARA",
  "userKey": "ALEX001"
}
```

The client currently defaults `userKey` to `A` if omitted by a direct caller, but normal app flows pass the signed-in user's key.

## Response shapes used by the frontend

The fields below are the minimum fields the UI reads. Additional backend fields may be returned.

### Category

```json
{
  "id": "food",
  "label": "Food & Drinks",
  "icon": "🍜",
  "color": "#f97316"
}
```

### User

```json
{
  "userKey": "ALEX001",
  "name": "Alex",
  "monthlyIncome": 5000,
  "fixedExpenses": 1500,
  "savingAmount": 2250,
  "dailyBudget": 58.33,
  "avatar": "🙂"
}
```

### Daily record and expense

```json
{
  "date": "2026-12-03",
  "userKey": "ALEX001",
  "baseBudget": 58.33,
  "carryOver": 2.5,
  "availableBudget": 60.83,
  "expenses": [
    {
      "id": 123,
      "amount": 15,
      "category": "food",
      "note": "Lunch",
      "time": "2026-12-03T12:30:00+08:00"
    }
  ]
}
```

Expense `id` is used in the delete URL. The client expects `expenses` to be an array, including when empty.

### Couple and dashboard

The couple response is read for `isLinked`, `coupleCode`, `userKeyA`, and `userKeyB`. `userKeyA`/`userKeyB` can be absent while the first member has reserved a code.

```json
{
  "isLinked": true,
  "coupleCode": "ALEX&SARA",
  "userKeyA": "ALEX001",
  "userKeyB": "SARA001"
}
```

The dashboard response is read for `userA` and `userB`, each containing `name`, `avatar`, `spent`, `budget`, and `streak`:

```json
{
  "userA": { "name": "Alex", "avatar": "🙂", "spent": 15, "budget": 60.83, "streak": 4 },
  "userB": { "name": "Sara", "avatar": "😊", "spent": 20, "budget": 55, "streak": 2 }
}
```

`GET /users/{userKey}/stats/streak` is present in the API wrapper but its response is not currently consumed elsewhere, so this contract intentionally does not assume a shape for it.

## Status codes and errors

The client handles any 2xx response as success and explicitly handles `204` without a body. For errors it looks for JSON `detail` or `title`. The exact backend status codes are not represented in this repository; a compatible API should use conventional codes such as `400` for invalid input, `404` for a missing user/record/expense, `409` for duplicate or conflicting user/couple links, and `5xx` for server failures, with a JSON error body such as:

```json
{ "detail": "A user with this key already exists." }
```

These status recommendations are contract guidance, not verified behavior of the current backend.

## Client/backend gaps to confirm

1. Confirm exact response schemas and status codes with the backend source or live API, especially streak, empty records, couple dashboard, and expense create/delete.
2. Confirm whether a missing record returns `404`, an empty record, or another response. The current client expects JSON record data when successful.
3. The login screen says no password is required and the API wrapper sends no credential. Confirm that `userKey`-only access is intended and that partner data cannot be accessed by guessing keys.
4. Verify that deleting an expense is scoped to the path's user and that couple endpoints validate membership before returning partner information.
