# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/coral-tapir-49-5958/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/coral-tapir-49-5958/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar, model radar-2: every rankable pre-token protocol in the sealed DefiLlama snapshot, ranked by an implied token value priced from the market itself — the median market-cap-per-dollar-of-TVL of the tokened protocols in the same category — adjusted for seven-day growth, age with no token, chain breadth, and a plausibility discount for protocols the house watchlist left out. Each row carries a seven-step farm plan with costs and times. The dashboard is a static page: a sortable, filterable board, a detail view for every protocol, a live-token view, and the peer-multiple evidence table.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Then open `out/dashboard/index.html` in a browser. Node 22.18 or later, standard library only, no install.

---

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
