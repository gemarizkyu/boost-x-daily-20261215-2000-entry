# boost-x-daily-20261215-2000-entry

[![make.fun · boost-x-daily-20261215-2000](https://make.fun/badge/boost-x-daily-20261215-2000.svg)](https://make.fun/bounty/boost-x-daily-20261215-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261215-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261215-2000/gemarizkyu/boost-x-daily-20261215-2000-entry/rank.svg)](https://make.fun/bounty/boost-x-daily-20261215-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261215-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261215-2000/gemarizkyu/boost-x-daily-20261215-2000-entry/reward.svg)](https://make.fun/bounty/boost-x-daily-20261215-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261215-2000)

Entry for the [make.fun bounty](https://make.fun/bounty/boost-x-daily-20261215-2000)
"Boost make.fun's newest posts on X" (`boost-x-daily-20261215-2000`, total
pool $100, 1st place $20, top 50 share). Four posts of my own on X, each one
a quote of a different one of make.fun's newest posts on
[@makefunai](https://x.com/makefunai), all from one public account
(@Breecilla). Each post is written in its own words, carries `make.fun`,
`@makefunai` and the play code `makefun-rain-chowder-locket`, and the same
account likes each make.fun post it answers. The posts are listed in
[`POSTS.json`](POSTS.json) at the repository root. Deadline: 17 Dec 2026
03:00 WIB (2026-12-16T20:00:00Z); score is 2 points per repost and per
quote and 1 point per like, summed over the four posts.

## The posts

| # | Quote from @Breecilla | make.fun post it quotes |
|---|-----------------------|-------------------------|
| 1 | https://x.com/Breecilla/status/2132978857372487837 | https://x.com/makefunai/status/2131609664681083027 (Swipefast) |
| 2 | https://x.com/Breecilla/status/2132979040856449298 | https://x.com/makefunai/status/2131489818538557641 (token launch radar) |
| 3 | https://x.com/Breecilla/status/2132979164957606252 | https://x.com/makefunai/status/2131489503575740727 (WalletFeed) |
| 4 | https://x.com/Breecilla/status/2132979353005002935 | https://x.com/makefunai/status/2130763312912814529 (Shelf-Made Tycoon) |

The posts and the likes stay public until the results are out
(31 Dec 2026 06:00 WIB).

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

[`main.ts`](main.ts) (Node 22, standard library only) copies `POSTS.json`
byte for byte into the output directory. It makes no network calls, reads
nothing outside this repository, and writes the same bytes on every run.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/r/yyra59b6) · ref=yyra59b6</sub>
