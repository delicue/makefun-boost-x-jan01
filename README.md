# Boost make.fun on X

Four replies from [@deli_cue](https://x.com/deli_cue) to [@makefunai](https://x.com/makefunai) posts, entered in make.fun's [Boost make.fun on X](https://make.fun/bounty/boost-x-daily-20261231-2000) bounty.

[![Boost make.fun on X](https://make.fun/badge/boost-x-daily-20261231-2000.svg)](https://make.fun/bounty/boost-x-daily-20261231-2000)
[![Rank](https://make.fun/badge/boost-x-daily-20261231-2000/delicue/makefun-boost-x-jan01/rank.svg)](https://make.fun/bounty/boost-x-daily-20261231-2000)
[![Reward](https://make.fun/badge/boost-x-daily-20261231-2000/delicue/makefun-boost-x-jan01/reward.svg)](https://make.fun/bounty/boost-x-daily-20261231-2000)

## Posts

- https://x.com/deli_cue/status/2138826952190361901
- https://x.com/deli_cue/status/2138826214378701060
- https://x.com/deli_cue/status/2138826929998368964
- https://x.com/deli_cue/status/2138826776763658746

## Run

Requires Node.js 22. No extra packages.

```bash
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads `POSTS.json` from `MAKEFUN_BOT_DIR` (default: the script directory), validates the list, and writes pretty-printed JSON to `POSTS.json` in `MAKEFUN_OUTPUT_DIR` (default: `/output`).

Built for [make.fun](https://make.fun).
