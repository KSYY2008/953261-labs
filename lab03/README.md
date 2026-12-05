# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | KYAW SU YEE YWAL |
| **Nickname** | JOPHIAL |
| **Student ID** | 692115504 |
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

_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_

Fetch needs to swait twice because the first one waits for the response while the second one reads and parse the json into js data.
While the page waits, it shows "Loading menu...." and when it fails it shows an error message, "Sorry, the menu could not be loaded (HTTP 500). Please try again later.".
## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
I used Gemini for concepts explanation and teaching me things I find confusing and didn't understand. 
