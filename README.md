# Reverify

A browser app that fact-checks a claim. Paste a sentence or a paragraph, and Reverify asks Google Gemini to check it against live web search, then shows a score from 0 to 100, a verdict, the reasons behind it and two or three source links you can open yourself.

![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Gemini API](https://img.shields.io/badge/Gemini%20API-Search%20grounding-4285F4?logo=google&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-charts-FF6384?logo=chartdotjs&logoColor=white)
![No build step](https://img.shields.io/badge/build-none-2b6cb0)

## What you get

- An overall authenticity score (0 to 100) drawn as a doughnut chart, and three or four factor scores as a bar chart.
- A verdict such as Genuine, Mixed or False, with the reasons and suggestions for checking further.
- Two or three evidence links from Gemini's grounded web search.
- A model picker, plus a "Detect models" button that lists the Gemini models your key can use.

## How it works

```mermaid
flowchart LR
  t[Your text] --> p[Prompt asking for<br/>a JSON verdict]
  p --> g[Gemini generateContent<br/>with Google Search grounding]
  g --> j[JSON check and repair]
  j --> ui[Score, verdict, reasons,<br/>sources, charts]
```

The model is asked for a fixed JSON shape. Models sometimes wrap JSON in extra text or code fences, so the app extracts and repairs the JSON before it draws anything, and shows a clear message when it cannot.

## Run it

No install and no build. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

1. Click **Settings**.
2. Paste a Gemini API key (free from [Google AI Studio](https://aistudio.google.com/app/apikey)) and save it.
3. Paste the text to check and click **Analyze**.

The key stays in your browser's `localStorage` and goes only to Google's Gemini API. There is no `.env` file and no key in this repository.

## Security note

Calling Gemini straight from the browser with the user's own key is fine for a personal tool. A public product should put the call behind a small server so the key never reaches the page, because anyone with developer tools can read `localStorage`.

## Files

| File | What it holds |
|---|---|
| `index.html` | the page and the settings panel |
| `app.js` | the Gemini call, JSON repair, rendering and charts |
| `styles.css` | the styles |

---

Built by [Kshitiz Saxena](https://kshitizsaxena.dev).
