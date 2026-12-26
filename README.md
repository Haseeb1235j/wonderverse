# WonderVerse

**Follow your curiosity.** WonderVerse is a learning web app where you search any topic and explore it in several ways: as a short story, a plain explanation, a diagram or a quiz. Content comes from Wikipedia, and every summary links back to its source article.

Live demo: https://haseeb1235j.github.io/wonderverse/

## Features

- **Topic search** using the Wikipedia API, with spelling suggestions and a choice list for ambiguous topics instead of guessing.
- **Five ways to explore a topic:** Story, Explain, Diagram, Quiz and Explore modes, generated from the article's introduction.
- **Explain mode** with key terms and a simpler "explain like I'm 10" view, plus related videos from Wikimedia Commons.
- **Read aloud** using the browser's built-in text-to-speech.
- **Saved topics, progress dashboard and achievements**, stored locally in the browser.
- **Optional web search backend** (Node.js) that tries Tavily, Serper and Brave Search in order, with per-provider request caps, a daily limit and a usage ledger so it never overspends free credits. See [server/README.md](server/README.md).

## Tech stack

- Vanilla JavaScript (ES modules) with a hash-based router, built with Vite
- Node.js built-in HTTP server for the optional search backend (no extra packages)
- Node.js test runner (`node --test`)
- GitHub Actions workflow that builds the app and deploys it to GitHub Pages

## Run locally

Requires Node.js 22.9 or later.

```bash
npm install
npm run dev
```

Then open the address Vite prints (usually http://localhost:5173).

To build for production:

```bash
npm run build
npm run preview
```

Web search is off by default. To turn it on, follow the setup in [server/README.md](server/README.md).

## Tests

```bash
npm test
```

The tests cover Wikipedia search and suggestions, disambiguation, navigation and stale responses, escaping of untrusted text, source document accuracy, and the search backend's provider fallback, budget limits and failure handling.

## Project structure

```
src/
  pages/        Home, Search, Topic, Saved, Dashboard, Badges, Diagrams, About
  components/   UI components and the five exploration modes
  generators/   Story, explanation, diagram and quiz generators
  services/     Wikipedia, web search, storage and voice services
server/         Optional web search backend
tests/          Node.js tests
```

## Also in this repo

`trading.html` is **Signal Desk**, a separate experimental page that analyses public market chart data. It is not part of the WonderVerse learning app.
