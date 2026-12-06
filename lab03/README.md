# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _your full name_ |
| **Nickname** | _your nickname_ |
| **Student ID** | _6xxxxxxxx_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

fetch uses two awaits because the first one waits for the response and the second one reads the JSON body. While waiting it shows "Loading menu..." and when it fails it shows an error message.

## AI-use statement

I used gemini to check errors, fix code step by step, and check git
