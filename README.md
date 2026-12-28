# World desk

A static news site: every story has a short and a full version, plus an AI analysis for the world, Singapore and the reader.

- `index.html`: the page
- `news.json`: the day's stories
- `map.svg`: the world map (land outlines from Natural Earth via world-atlas)

The Ask chat uses Claude and only appears when the page is opened as a Claude artifact.

Run it locally with `python3 -m http.server`, then open http://localhost:8000.

Articles and analysis are written by Claude, an AI, from the reports linked under each story.
