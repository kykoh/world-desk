# World desk

A static news site: every story has a short and a full version, plus an AI analysis for the world, Singapore and the reader.

- `index.html`: the page
- `news.json`: the day's stories
- `art/`: original illustrations. Each story in `news.json` picks one with its `art` field
- `map.svg`: the world map (land outlines from Natural Earth via world-atlas)

## Ask chat

- Opened as a Claude artifact, the chat uses the viewer's Claude account.
- Anywhere else (GitHub Pages, localhost), it uses Google's Gemini API on the free tier. Each reader pastes their own key from Google AI Studio. The key stays in that reader's browser and is sent only to Google. Never commit a key to this repo.
- The model is set by `MODEL` in `index.html`. The free tier has no web search, so answers rely on the day's stories and the model's own knowledge.

`news.json` is refreshed every morning by a scheduled task.

Run it locally with `python3 -m http.server`, then open http://localhost:8000.

Articles and analysis are written by Claude, an AI, from the reports linked under each story.
