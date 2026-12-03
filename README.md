# The Most Honest Warning Label for Humans

[![make.fun · u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![rank](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/trellisy/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/rank.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![reward](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/trellisy/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/reward.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)

Entry for the make.fun bounty
[u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
— one warning label for the box of a human being, one line of plain
text, at most 25 words.

## The label

> WARNING: Contains 206 bones, one grudge from 2019, and a password forgotten three times this week.

An ingredient list for a human: the real bone count, one old grudge
that never got returned, and a password the owner has already lost
three times this week. Funny because it is an inventory; painful
because every item on it is true.

## How it runs

`main.ts` (Node 22+) writes the label to `/output/entry.txt` — nothing
else, no network, no input. It checks the published gate first (1–180
characters, at most 25 words) and fails loudly if the label ever
breaks it.

```
node main.ts
```

## License

MIT. See [LICENSE](LICENSE).
