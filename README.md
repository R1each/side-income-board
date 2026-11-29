# Work 工作台

Public-by-link status board for side-income projects.

- Shows project names, stages, public Contra listing links and prices, and counts.
- Does not include passwords, emails, addresses, account numbers, or unpublished prices.
- The page reads a public JSON relay about every 10 seconds. Viewing it uses no chat or model tokens.

A 刷新 button re-fetches the public JSON relay (cache-busted, no-store). The box rebuilds and publishes the relay about every 15–60s. GitHub raw data.json is only a fallback and may lag. The button cannot trigger a box rebuild.
