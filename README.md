# AI Architects · Project 2: The news bot (checkpoint)

This project is designed to run directly in **Google AI Studio**. The news bot is enabled (`"newsBot": true`) and serves headlines from `public/news.json` in the Google AI Studio preview.

Known on purpose: the bot has no memory yet, so the same stories repeat after a few runs. Learners fix this in Project 4.

## Running in Google AI Studio

This app is configured to run exclusively in **Google AI Studio**.

1. Open the project in **Google AI Studio**.
2. Use the **Google AI Studio preview** to view the live news website (served automatically via `server.js`).
3. Edit `config.json` directly in Google AI Studio to change the `topic`, `feedUrl`, `maxArticles`, `aiSummaries`, or `summaryPrompt`.
4. To enable AI summaries, set `"aiSummaries": true` in `config.json` and configure `GEMINI_API_KEY` in your environment secrets.
5. Use **Save to GitHub** in Google AI Studio if you want to sync updates to a GitHub repository and publish via GitHub Pages.

## How this project works

| File | What it does |
| --- | --- |
| `index.html` | The website interface that reads `./news.json` and displays headlines, dates, and summaries. |
| `server.js` | Serves `index.html` and `public/news.json` inside the Google AI Studio runtime. |
| `public/news.json` | The news data the website displays. Updated automatically by the news bot. |
| `config.json` | The settings learners change: topic, feed URL, AI summaries on/off, and the summary prompt. |
| `scripts/update-news.mjs` | The news bot. Reads the configured feed, optionally asks Gemini for summaries, and saves `public/news.json`. |
| `.github/workflows/update-site.yml` | Scheduled workflow (every 3 hours in CET/CEST) that updates `public/news.json` and deploys to GitHub Pages when connected to GitHub. |

## Topic feeds (checked 5 Oct 2026)

| Topic | feedUrl |
| --- | --- |
| Science (written for ages 10-14) | https://www.snexplores.org/feed |
| Space | https://www.nasa.gov/news-release/feed/ |
| Tech and startups (teacher check for suitability) | https://techcrunch.com/feed/ |

Part of the JetLearn **AI Architects** course, Projects 1-4.
