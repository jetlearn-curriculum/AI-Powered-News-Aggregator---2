# AI Architects · Project 2: The news bot (checkpoint)

## Overview

This project is an automated news aggregator website (**AI-Powered News Aggregator**) designed to run directly in **Google AI Studio**. It displays curated articles from an RSS/Atom feed (currently **Science News** from Science News Explores) and can optionally generate kid-friendly AI summaries using Gemini.

- **Website (`index.html`)**: A responsive, dark-themed card layout that fetches `./news.json` and displays the topic title, last-updated timestamp, and up to 12 article cards (title link, publish date, snippet or AI summary, and an `AI summary` tag when available).
- **Web Server (`server.js`, `package.json`)**: A lightweight Express server that serves `index.html` and `public/news.json` inside the Google AI Studio preview.
- **News Data (`public/news.json`)**: Stores the saved headlines displayed on the page. Because the bot is at the Project 2 checkpoint without deduplication memory yet, repeated articles appear across runs (learners fix this in Project 4).
- **Configuration (`config.json`)**: Controls `topic`, `feedUrl`, `maxArticles` (`12`), `newsBot` (`true`), `aiSummaries` (`false`), Gemini `model`, and `summaryPrompt`.
- **News Bot (`scripts/update-news.mjs`)**: Fetches and parses the configured feed, optionally calls the Gemini API when `aiSummaries` is `true` and `GEMINI_API_KEY` is provided, and writes the latest articles to `public/news.json`.
- **Automation & Deployment (`.github/workflows/update-site.yml`)**: A GitHub Actions workflow scheduled every 3 hours in CET/CEST (`Europe/Berlin`) to run the news bot, commit updated `public/news.json`, and publish the static site to GitHub Pages when connected to GitHub.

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
| `package.json` | Defines project metadata and scripts for the Google AI Studio runtime. |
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
