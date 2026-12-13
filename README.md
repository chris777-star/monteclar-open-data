# Monteclar Open Data

Open CSV datasets published by **[Monteclar](https://monteclar.com/)** covering measured RNG free-demo session telemetry and published provider RTP specifications.

- **Publisher:** [Monteclar editorial desk](https://monteclar.com/en/about) (`https://monteclar.com`)
- **Methodology & verification rules:** [https://monteclar.com/en/methodology](https://monteclar.com/en/methodology)
- **How free-demo sessions are recorded:** [https://monteclar.com/en/games/played/how-we-play](https://monteclar.com/en/games/played/how-we-play)

---

## Datasets in this repository

### 1. `played-slots.csv` (351 Pragmatic Play games, 381,000 recorded demo spins)

Canonical URL: [`https://monteclar.com/data/played-slots.csv`](https://monteclar.com/data/played-slots.csv)

Measured free-demo session telemetry recorded per game (typically 1,000+ rounds per title in the provider's official free demo):

- `slug`, `game`, `provider` — game identifier and studio
- `rounds`, `sessions`, `played_from`, `played_to`, `currency`, `bet_cents`, `default_bet_cents` — session parameters and dates
- `net_bets`, `return_pct` — observed return over the recorded sample (sample telemetry, not a long-run mathematical RTP proof)
- `wins`, `hit_rate`, `hit_rate_lo95`, `hit_rate_hi95`, `wins_under_stake_share` — empirical hit frequency with 95% Wilson confidence bounds and sub-stake win share
- `largest_win_x`, `longest_dry_run`, `deepest_fall_bets`, `stretches`, `stretches_above` — observed volatility and drawdown metrics
- `bonus_triggers`, `bonus_gap_median`, `bonus_best_x`, `bonus_share`, `respin_triggers`, `respin_best_x`, `picks`, `other_respin_rounds` — feature trigger counts and payouts
- `rtp_demo_reported`, `rtp_published`, `max_win_x`, `max_win_odds` — in-demo help-screen RTP (where shown) next to the provider's published game-sheet RTP
- `log_sha256` — SHA-256 digest(s) of the raw spin logs

### 2. `rtp-publicado.csv` (959 published provider game-sheet records)

Canonical URL: [`https://monteclar.com/data/rtp-publicado.csv`](https://monteclar.com/data/rtp-publicado.csv)

Provider-published RTP figures read directly from official studio game pages, with exact reading dates and source URLs:

- `provider`, `game`, `slug`, `game_type`, `volatility_declared`, `demo`
- `rtp_published`, `rtp_as_printed` — numeric RTP and exact text printed on the studio page
- `source_url`, `read_on` — primary source URL and ISO reading date (`YYYY-MM-DD`)

---

## Attribution

When citing or reusing these tables, please link to the canonical dataset or methodology page on **[monteclar.com](https://monteclar.com/en/methodology)**. Informational content for adults 18+.
