# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Noppadon Hemathad_ |
| **Nickname** | _Phuvii_ |
| **Student ID** | _692115023_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200, greeting JSON |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all menu items (or filtered by `?category=`) |
| `GET /api/menu/:id` | 200, one item, or 404 if not found |
| `POST /api/orders` | 201, new order, or 400 if bad input |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/:id` | 204, no body, or 404 if not found |
| `ALL /api/*` | 404, unknown `/api` route error |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

I learned that 404 means the URL or item isn't there, while 400 means I sent bad data in the request. My orders also reset after every restart since they're only kept in an array in memory instead of a database.

## AI-use statement

Used Gemini to help fix Git/npm setup errors and review `app.js` routes.
