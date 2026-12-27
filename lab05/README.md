# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Noppadon Hemathad_ |
| **Nickname** | _Phuvii_ |
| **Student ID** | _692115023_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items`, `shop` |
| `/menu/:id` | `item.ejs` | `title`, `item`, `shop` |
| `/about` | `about.ejs` | `title`, `shop` |
| other routes | `404.ejs` | `title`, `shop` |
```[cite: 23, 25, 37, 45]

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

In EJS, <% %> runs code like loops or if without showing text, <%= %> prints text safely, and <%- %> inserts raw HTML like partials. Using partials lets us write the head, header, and footer once and update them in one place.

## AI-use statement

I used Gemini to review EJS template edits, and debug error messages.
