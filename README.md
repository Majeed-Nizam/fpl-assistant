# FPL Assistant

A Fantasy Premier League assistant for my weekly squad decisions. The plan is for
it to track my team's state, predict expected points (xP) for each player and
gameweek, and suggest transfers, captain, bench and chip timing.

It's a work in progress. So far it covers the first two steps of the roadmap
below, which means it knows where the season is and exactly what my team can do
going into the next deadline. It doesn't predict points or suggest transfers yet.

## Why I'm building this

I play FPL and wanted a tool that handles the bookkeeping and, eventually, the
predictions behind my weekly picks. I'm building it together with an AI coding
assistant (Claude). I set the design and make the calls, and I work through each
part with it so I understand how all of it works.

## Setup

```bash
python3.12 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

Put your own team ID in `fpl.toml`. It's the number in your Points page URL.

## Commands

```bash
.venv/bin/fpl status     # current gameweek, next deadline, chip windows, rules
.venv/bin/fpl team       # squad, bank, selling prices, free transfers, chips
.venv/bin/fpl snapshot   # archive today's prices, flags and news (run daily)
.venv/bin/pytest         # run the tests
```

## Layout

```
src/fpl/
  api.py       thin client for the FPL API (raw JSON in, raw JSON out)
  season.py    which gameweek it is, chip windows, game rules
  snapshot.py  daily archive of the data the API overwrites
  state.py     the team: squad, selling prices, free transfers, chips
  cli.py       the `fpl` command
tests/         fast tests on hand-built data, no network
data/          downloaded data (not in git)
fpl.toml       settings (team ID)
```

## Roadmap

1. Foundation. API client, snapshots, season status (done)
2. State engine. Squad, bank, selling prices, free transfers, chips used (done)
3. Baseline xP and optimizer, good enough for real decisions
4. Models. Team strength to clean sheets, minutes, attacking rates, defcon, saves and bonus
5. Backtest. Walk-forward on last season against simple baselines
6. Interface. Lock, ban and minutes overrides, chip what-ifs, Streamlit
