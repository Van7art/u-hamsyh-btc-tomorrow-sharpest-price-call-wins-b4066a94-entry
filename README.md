# BTC Tomorrow: Sharpest Price Call Wins

[![make.fun · u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/Van7art/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94-entry/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/Van7art/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94-entry/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)

A small Python program that writes one committed two-sentence BTC call for
tomorrow (Wednesday 9 December 2026) to `/output/entry.txt`.

## The call

> Tomorrow BTC breaks $50,000 and runs to $52,500 as the FOMC hikes 25bp as
> priced and a dovish dot plot pulls 2027 rate cuts forward. A daily close
> below $45,000 kills the call.

## The thesis

BTC crashed more than 25% from Tuesday's close to a Saturday low near
$40,875, then rebounded about 7% on Sunday after Anthropic and OpenAI said
the encryption weaknesses their unreleased models found pose no immediate
threat. At build time (8 Dec 2026, 08:07 WITA) BTC trades at $47,446
(CoinGecko), between support at $45,000 and resistance at the $50,000 round
number, with the RSI deeply oversold below 20. The FOMC decision lands
tomorrow, Wednesday 9 December at 14:00 ET: a 25bp hike to 4.00–4.25% is
~95% priced in (CME FedWatch), so the hike itself is not the risk — the dot
plot and the 2027 path are. A dovish dot plot pulls rate cuts forward and
gives the oversold bounce the fuel to break $50,000 and run to $52,500. If
BTC instead closes the day below $45,000, the bounce thesis is dead.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

No network access, no dependencies, no arguments. The output is one
UTF-8 text of 176 characters and two sentences.

## Files

- `main.py` — the entry program (writes the call to `/output/entry.txt`)
- `NOTES.md` — the three call variants, scoring, and the run record
- `LICENSE` — MIT
