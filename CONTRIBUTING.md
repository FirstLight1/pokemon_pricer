# Contributing to Pokémon TCG Price Checker

Start with [the setup guide](README.md). For an issue, include the browser, query, printing and price source. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Check both marketplaces with sample data. Include a missing result and verify that the server key is never embedded in the browser bundle.

```sh
npm ci
node --check script.js
node --check functions/pokemon-api.js
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
