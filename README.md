# Scooter Sharing Israel

Scooter Sharing Israel is an independent, NGO-style public information website about shared e-scooter operators in Israel.

## Product Identity

This project is:

- A neutral consumer-information and research website.
- A public comparison of Israeli shared e-scooter operators, city coverage, pricing visibility, app rules and data feeds.
- Independent from every operator listed on the site.
- Designed to improve transparency around micromobility rules, parking zones and public data.
- Available in English and Hebrew.

This project is **not an app**, booking platform, marketplace, scooter operator or commercial affiliate website.

## Editorial Principles

The website should remain factual, cautious and useful:

1. Prefer official operator location, safety, terms, app-store and support pages.
2. Show direct source links beside operator and pricing information.
3. Record the date on which information was checked.
4. Label app-only, unknown, media-based or partially inferred information clearly.
5. Never invent unlock fees, minute prices, fleet sizes or operating hours.
6. Distinguish verified operator presence from permit/media mentions.
7. Remind riders that the final operator app controls prices, parking and ride rules.

The current operator research was checked on **23 June 2026**.

## Current Website Features

- Operator cards with dated snapshots and sources.
- Filters for city, use case, service model, pricing model and visitor status.
- Approximate city coverage map, not live scooter locations.
- Operator comparison table.
- English and Hebrew content with RTL support.
- Methodology, guide, FAQ and research-based articles.

## Technology

The website is deliberately static and requires no backend or build step:

- HTML for pages.
- CSS in `css/styles.css`.
- Vanilla JavaScript in `js/`.
- Leaflet for the approximate coverage map.
- GitHub Pages-compatible static hosting.

The primary operator dataset is `js/providers.js`.

## Project Structure

```text
index.html              Main operator overview and map
compare.html            Operator comparison table
methodology.html        Inclusion and verification policy
guide.html              Consumer guide
faq.html                Frequently asked questions
blog.html               Research article index
blog-*.html             Informational articles
css/styles.css          Active site styles
js/providers.js         Primary researched operator dataset
js/app.js               Operator cards and filters
js/compare.js           Comparison table rendering
js/i18n.js              English/Hebrew translations
js/map.js               Approximate coverage map
```

## Running Locally

No installation or compilation is required. Serve the directory with any static server:

```bash
npx serve .
```

Then open the local URL printed by the server.

## Updating Operator Data

When updating `js/providers.js`:

1. Research official operator sources first.
2. Confirm city presence, app links, terms, helmet/licence rules and public data feeds.
3. Update both English and Hebrew summaries.
4. Update `lastChecked` and `lastCheckedHe` with an exact date.
5. Add supporting URLs to the operator's `sources` array.
6. Explain uncertainty in `dataStatus` and `dataStatusHe`.
7. Test English, Hebrew, desktop and mobile views.

## Disclaimer

Scooter Sharing Israel is not affiliated with the listed operators. Prices, service areas, vehicle availability, parking rules, eligibility and app access can change. Riders must verify final terms directly in the operator app before riding.
