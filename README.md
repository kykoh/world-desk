# World desk

A static news site: every story has a short and a full version, plus an AI analysis for the world, Singapore and the reader.

- `index.html`: the page
- `news.json`: the day's stories
- `map.svg`: the world map (land outlines from Natural Earth via world-atlas)

## Ask chat

- Opened as a Claude artifact, the chat uses the viewer's Claude account.
- Anywhere else (GitHub Pages, localhost), each reader adds their own Claude API key in the chat panel. The key stays in that reader's browser and is sent only to `api.anthropic.com`. Never commit a key to this repo.
- The model is set by `MODEL` in `index.html`.

Run it locally with `python3 -m http.server`, then open http://localhost:8000.

Articles and analysis are written by Claude, an AI, from the reports linked under each story.
