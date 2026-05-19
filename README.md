# Pokémon TCG Price Checker

A small web app that looks up Pokémon trading card prices. It prefers CardMarket (EU, €) data and falls back to TCGPlayer (US, $ converted to €) when CardMarket prices aren't available.

## Features

- Search by name (`Pikachu`), by number (`25`), or both (`Pikachu 25/124`)
- Shows card image, set, rarity, and prices (average sell, 7-day average, trend, low, low foil)
- Auto-converts USD → EUR when falling back to TCGPlayer
- API key kept server-side via a Netlify Function proxy

## Stack

- Static frontend: `index.html`, `style.css`, `script.js`
- Netlify Function (`functions/pokemon-api.js`) proxies requests to the [Pokémon TCG API](https://pokemontcg.io/) using `axios`

## Setup

1. Install dependencies:
   ```
   npm install
   ```
2. Get an API key from [pokemontcg.io](https://dev.pokemontcg.io/).
3. In Netlify, set the environment variable:
   - `POKEMON_TCG_API_KEY` = your key

## Local development

Use the Netlify CLI to run the static site together with the function:

```
npm install -g netlify-cli
netlify dev
```

Then open the local URL it prints (usually `http://localhost:8888`).

## Deploy

Deploys to Netlify. The redirect in `netlify.toml` routes `/api/*` to the function:

```
/api/pokemon-api?q=...  →  /.netlify/functions/pokemon-api?q=...
```

## Notes

- The USD→EUR rate is a hardcoded constant (`0.92`) in `script.js`. Adjust as needed.
