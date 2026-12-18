# pump.fun graduates: 5 to 8 days later (Dec 2026 sample)

Open data from [Squelch](https://squelchalerts.com/?utm_source=github&utm_medium=data&utm_campaign=meme_1218), a crypto alerts Telegram bot.

## What we measured
- Our read-only recorder watched pump.fun from Dec 11 to 16, 2026 (UTC): 302,253 new Solana coins, about 50,000 a day. It polls pump.fun's public "new" board every 20 seconds plus the PumpPortal feed, so it may miss a few.
- 4,126 of those coins graduated to a PumpSwap pool: 1.37% (about 1 in 70).
- Correction (Dec 18, 2026): an earlier version also counted non-Solana coins that pump.fun's board lists, and said 456,621 coins (~76,000 a day) and 0.90%. The 400-coin results below are unchanged.
- We picked 400 graduates at random (graduated Dec 11 to 13, UTC) and checked each on GeckoTerminal on Dec 18, 2026 at 12:27 PM US Central, about 5 to 8 days after graduation.

## Results (400 coins)
| Measure | Coins | Share |
|---|---|---|
| Zero trading volume in the past 24 hours | 328 | 82% |
| Under $100 of trading volume in the past 24 hours | 376 | 94% |
| Fully diluted value under $10,000 | 367 | 92% |
| Fully diluted value of $1M or more | 7 | 1.8% |

Median fully diluted value: about $1,000.

## File
`pumpfun_graduates_sample_2026-12-18.csv`: mint (contract address), symbol, graduation time (UTC), fully diluted value, pool reserve and 24h volume in USD at the time of the check.

## Notes
- This describes one sample week. It is not a forecast for any coin and not financial advice.
- Fully diluted value is price times total supply. With thin trading it can be far above what could actually be sold.

## Check a coin yourself
Free Telegram bot: [@SquelchCheckBot](https://t.me/SquelchCheckBot) (bundled launches, honeypots, mint and freeze powers, LP lock, holder concentration).
Alerts: [@SquelchAlertsBot](https://t.me/SquelchAlertsBot?start=github_meme_1218) (24h free trial).
