# Pokémon TCG Price Checker

Look up a card by name or collector number. Results include the image, set, rarity and available prices.

[Try the live app](https://pokemontcgpricecheck.netlify.app/) · [Search logic](script.js) · [Netlify function](functions/pokemon-api.js)

![Search results for Pikachu showing different printings and price fields](docs/images/results.webp)

## Try a search

Enter `Pikachu` for a name, `25` for a number or `Pikachu 25/124` for both. The parser uses the numerator for the number filter. Confirm the set and artwork in the results.

Cardmarket is the preferred source. When its primary fields are unavailable, the app uses the first TCGplayer price variant and converts USD to EUR at a fixed **0.92** rate. Treat conversions as estimates and verify the finish, currency and listing before buying or selling.

## Local development

Use Node.js 22 and npm. Request a [Pokémon TCG API key](https://dev.pokemontcg.io/) and keep it out of the client files.

```sh
git clone https://github.com/FirstLight1/pokemon_pricer.git
cd pokemon_pricer
npm ci
cp .env.example .env
```

Set `POKEMON_TCG_API_KEY` in the local file. Run `npx netlify-cli dev` and open the URL it prints. A static file server alone cannot run the API proxy.

## Request path

```mermaid
flowchart LR
    A[Search form] --> B["/api/pokemon-api?q=..."]
    B --> C[Netlify Function]
    C --> D[Pokémon TCG API]
    D --> C --> A
```

[netlify.toml](netlify.toml) maps the API path to the function. For deployment, configure the key in Netlify for the Functions runtime. Avoid publishing local environment files. Test a name, a number, a missing result and a failed request. The browser should call only the local API route for the card query.
