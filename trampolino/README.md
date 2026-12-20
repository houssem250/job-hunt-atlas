# Trampolino

A standalone launchpad of 100+ job-search websites: search, filter, pin and open any platform in one click.

Trampolino is the springboard for a job search: a single page that opens the right website quickly. It is a launchpad, not a job-search engine. It does not collect jobs, track applications or store anything outside your browser.

## What it does

- **100+ platforms** across 12 categories: general job boards, Italian platforms, remote, tech, freelance, recruitment agencies, public employment, language and translation, seasonal and flexible work, aggregators and APIs, employer ATS platforms, and market intelligence.
- **Search** by name or purpose. Press `/` to jump to the search box, `Enter` to open the top result, or `Escape` to clear the search.
- **Filters** by category and by country or region: Italy, Europe or Global.
- **Pinned platforms** for the sites you use most, plus a **Recently opened** row.
- **Open all visible** launches every platform in the current filter, with a second click to confirm when it would open more than 8 tabs.
- **Cards** show the platform type, coverage, a one-line description, and an "Account needed" tag where it applies.

## How it works

Trampolino is one standalone HTML file with its own CSS and JavaScript. It has no backend, API calls or external dependencies, and the launchpad itself works offline. Pins and recently opened sites are saved in your browser's localStorage, so they stay on that browser and device. The page follows the system light or dark theme.

## Use it

Open [`trampolino.html`](trampolino.html) in any browser. For the best use, set it as your browser homepage so every search starts here. Opening job-search platforms requires an internet connection.

## Adding or editing a platform

Platforms are listed in the script in this format:

```js
[name, url, category, region, description, accountNeeded, type]
```

Add a row to add a site, and keep the category and region names exactly as the existing ones.

## Not included on purpose

Job scraping, application tracking, accounts and notifications. The goal is to get to the right website fast, nothing more.
