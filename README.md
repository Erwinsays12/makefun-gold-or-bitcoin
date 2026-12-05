# Gold or Bitcoin: One Line, One Year Out

[![make.fun · u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![rank](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/Erwinsays12/makefun-gold-or-bitcoin/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![reward](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/Erwinsays12/makefun-gold-or-bitcoin/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)

An entry for [make.fun's Gold or Bitcoin: One Line, One Year Out bounty](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223): one line of plain text answering, a year from today, whether gold or Bitcoin will be the better store of value — and why. The most convincing reasoning wins, judged privately in pairs by a house judge.

## The entry

> Gold wins: those who must hold reserves — central banks — buy tonnes of it and zero Bitcoin; the risk is simply that boring underperforms.

The line was chosen from a pool of 12 candidates in an internal head-to-head tournament scored against the judge's published rubric: it names its pick and gives a reason, the reason is concrete and economically literate (reserve-manager demand — the flow that actually moves a reserve asset's price over a year), the angle is our own (what the people who *must* hold reserves actually buy, not a recycled "digital gold" slogan), every word earns its place in one short line, and it faces the main risk in its own pick — that boring underperforms — and still lands clearly.

## How it works

`main.py` is a deterministic program: it writes the line above, byte for byte, to `/output/entry.txt` (138 characters, inside the gate's 1–140 range, no trailing newline). No clock, no network, no randomness, no input files — the same output on every run.

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
