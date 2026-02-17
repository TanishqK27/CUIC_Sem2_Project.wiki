# Team Task Briefs

## week1-odds-collection

# Week 1: OddsHarvester Setup + Data Collection + Validation

**Owner:** Alfie
**Deadline:** Thursday Feb 12
**Priority:** HIGH — sportsbook data is critical

---

## Your Role

Two tasks:
1. Get OddsHarvester running, scrape NBA odds, produce CSVs
2. Validate your own CSVs before handing to Dietrich

---

## ⚠️ DO NOT WAIT FOR ODDSHARVESTER TO WORK — CREATE DUMMY CSVs FRIDAY

**Build your conversion script against dummy JSON first. Don't block on OddsHarvester setup.**

### Dummy OddsHarvester JSON (`data/dummy_odds_harvester.json`)

Create a fake JSON matching OddsHarvester's output format with 3-5 games. Use this to build and test your conversion script Fri-Sat.

If OddsHarvester setup is slow, you still deliver:
1. Working conversion script (tested against dummy JSON)
2. Dummy CSVs in correct format
3. Fallback plan: use The Odds API instead

---

## ⚠️ STANDARDIZE FOR MATCHING — COORDINATE WITH MAX

**All your CSVs must use `team_abbr` (3-letter code) as the standard team identifier.**

Max's NBA data will also use `team_abbr`. This lets Dietrich join everything easily.

OddsHarvester may output full team names — your conversion script must map them to standard abbreviations.

### Standard Team Abbreviations (use EXACTLY these)

| team_abbr | team_name |
|-----------|-----------|
| ATL | Atlanta Hawks |
| BOS | Boston Celtics |
| BKN | Brooklyn Nets |
| CHA | Charlotte Hornets |
| CHI | Chicago Bulls |
| CLE | Cleveland Cavaliers |
| DAL | Dallas Mavericks |
| DEN | Denver Nuggets |
| DET | Detroit Pistons |
| GSW | Golden State Warriors |
| HOU | Houston Rockets |
| IND | Indiana Pacers |
| LAC | Los Angeles Clippers |
| LAL | Los Angeles Lakers |
| MEM | Memphis Grizzlies |
| MIA | Miami Heat |
| MIL | Milwaukee Bucks |
| MIN | Minnesota Timberwolves |
| NOP | New Orleans Pelicans |
| NYK | New York Knicks |
| OKC | Oklahoma City Thunder |
| ORL | Orlando Magic |
| PHI | Philadelphia 76ers |
| PHX | Phoenix Suns |
| POR | Portland Trail Blazers |
| SAC | Sacramento Kings |
| SAS | San Antonio Spurs |
| TOR | Toronto Raptors |
| UTA | Utah Jazz |
| WAS | Washington Wizards |

---

## CSV Format (MUST MATCH EXACTLY)

### sportsbook_matches.csv

| Column | Type | Example |
|--------|------|---------|
| external_id | string | "nba_20260210_lal_bos" |
| game_date | date | "2026-02-10" |
| home_team_abbr | string | "LAL" |
| away_team_abbr | string | "BOS" |
| commence_time | datetime | "2026-02-10 19:00:00" |

### sportsbook_odds.csv

| Column | Type | Example |
|--------|------|---------|
| external_id | string | "nba_20260210_lal_bos" |
| bookmaker | string | "fanduel" |
| home_odds | decimal | 1.95 |
| away_odds | decimal | 2.05 |

**Note:** `external_id` format is `nba_{YYYYMMDD}_{away_abbr}_{home_abbr}` (lowercase)

---

## Required Script

**Location:** `scripts/convert_odds_to_csv.py`

### `convert_to_csvs(json_path, output_dir="data") -> None`

**Flow:**
1. Load OddsHarvester JSON output
2. For each game:
   - Create match record with `external_id` = `nba_{game_id}`
   - For each bookmaker with h2h market:
     - Create odds record linking to `external_id`
3. Save `sportsbook_matches.csv`
4. Save `sportsbook_odds.csv`
5. Print row counts

---

## Task 2: Validate Your Own CSVs

You own the full pipeline: collect → convert → validate → deliver.

### Validation Script

**Location:** `scripts/validate_odds_csv.py`

**CLI:** `python validate_odds_csv.py <type> <path>`

**Functions:**

#### `validate_matches_csv(path) -> list`
**Checks:**
- Required columns: `external_id`, `home_team`, `away_team`, `commence_time`
- No NULL values in required columns
- No duplicate `external_id`
- `commence_time` parseable as datetime

**Returns:** List of issue strings (empty = passed)

#### `validate_odds_csv(path) -> list`
**Checks:**
- Required columns: `external_id`, `bookmaker`, `home_odds`, `away_odds`
- Odds in range 1.01 to 50
- Overround between 100-120%

**Returns:** List of issue strings

### Dummy Test CSVs (Friday)

Create these to test your validation works:

**1. Valid CSVs** - should PASS validation
**2. Invalid CSVs** - missing columns, bad odds values, should FAIL

---

## Workflow

1. **Fri-Sat:** Set up OddsHarvester, build validation script
2. **Tue:** Create DUMMY CSVs, test validation catches errors
3. **Wed:** Scrape real data, convert to CSV, self-validate
4. **Thu:** Hand validated CSVs to Dietrich

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| Dietrich | He loads your validated CSVs | Wed |
| Mya | Send her CSVs for EDA analysis | Sat-Mon |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/reference/csv-formats.md`

**OddsHarvester:**
- Repo: https://github.com/jordantete/OddsHarvester

**Fallback (if OddsHarvester fails):**
- The Odds API: https://the-odds-api.com/
- Existing client: `src/cuic_quant/data/odds_api.py`

---

## Done Checklist

**Collection:**
- [ ] OddsHarvester running
- [ ] Conversion script at `scripts/convert_odds_to_csv.py`
- [ ] `data/sportsbook_matches.csv` created
- [ ] `data/sportsbook_odds.csv` created

**Validation:**
- [ ] Validation script at `scripts/validate_odds_csv.py`
- [ ] Dummy test CSVs pass/fail correctly
- [ ] Real CSVs pass validation
- [ ] CSVs delivered to Dietrich

---

## Thursday Presentation (2 min)

1. Show OddsHarvester output (30 sec)
2. Run validation on your CSVs, show PASS (30 sec)
3. Show row counts and data sample (1 min)

---

## week1-metrics-module

# Week 1: Metrics Module

**Owner:** Ben
**Deadline:** Thursday Feb 12
**Priority:** HIGH — needed to evaluate any strategy

---

## Your Role

Build the metrics module. Calculate Sharpe ratio, max drawdown, win rate, etc. from backtester output.

---

## ⚠️ DO NOT WAIT FOR JAMES — START FRIDAY

**You have zero dependencies. Build and test your entire module against dummy data.**

Create this dummy DataFrame on Friday and develop against it:

| Column | Example Values |
|--------|----------------|
| timestamp | 2026-01-01, 2026-01-02, ... |
| game | "Lakers vs Celtics", ... |
| action | "BUY_HOME", "BUY_AWAY" |
| bet_size | 100.0, 150.0, ... |
| odds | 1.95, 2.10, ... |
| outcome | "WIN", "LOSS" |
| pnl | 95.0, -150.0, ... |
| cumulative_pnl | 95.0, -55.0, ... |
| bankroll | 10095.0, 9945.0, ... |

**Save as:** `data/dummy_backtest_output.csv`

Your module must work with this format. When James delivers his backtester, it will output this exact format — plug and play.

---

## Required Functions

**Location:** `src/cuic_quant/metrics/__init__.py`

### 1. `calculate_sharpe_ratio(returns, risk_free_rate=0.0, periods_per_year=252) -> float`

**Parameters:**
- `returns`: pd.Series of period returns
- `risk_free_rate`: float, annual risk-free rate
- `periods_per_year`: int, trading periods per year

**Returns:** float, annualized Sharpe ratio

**Formula:** `(mean_return - rf) / std_return * sqrt(periods_per_year)`

---

### 2. `calculate_max_drawdown(cumulative_pnl) -> float`

**Parameters:**
- `cumulative_pnl`: pd.Series of cumulative P&L values

**Returns:** float, max drawdown as decimal (0.15 = 15%)

**Formula:** `max((peak - value) / peak)` where peak is running maximum

---

### 3. `calculate_win_rate(outcomes) -> float`

**Parameters:**
- `outcomes`: pd.Series of 'WIN' or 'LOSS' strings

**Returns:** float, win rate as decimal (0.55 = 55%)

---

### 4. `calculate_profit_factor(pnl) -> float`

**Parameters:**
- `pnl`: pd.Series of individual trade P&Ls

**Returns:** float, gross profit / gross loss

**Edge cases:** Handle division by zero (all wins or all losses)

---

### 5. `calculate_all_metrics(trades_df) -> dict`

**Parameters:**
- `trades_df`: DataFrame with columns `pnl`, `cumulative_pnl`, `outcome`

**Returns:** dict with keys:
- `total_trades`: int
- `win_rate`: float
- `total_pnl`: float
- `sharpe_ratio`: float
- `max_drawdown`: float
- `profit_factor`: float

**Flow:**
1. Validate required columns exist
2. Calculate returns from pnl
3. Call each individual metric function
4. Return consolidated dict

---

## Module Structure

```
src/cuic_quant/metrics/
└── __init__.py    # All 5 functions + __all__ export
```

**Export:** All 5 functions in `__all__`

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| James | Get his output format, test with real output | Tue-Wed |
| Ismaeel | He tests your metrics | Thu |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/SOPs/modularity-upgrades.md`

**Libraries:**
- numpy: https://numpy.org/doc/
- pandas: https://pandas.pydata.org/docs/

**Reference:**
- empyrical (Quantopian metrics): https://github.com/quantopian/empyrical
- PyFolio: https://github.com/quantopian/pyfolio

---

## Done Checklist

- [ ] Module at `src/cuic_quant/metrics/__init__.py`
- [ ] All 5 functions implemented
- [ ] Edge cases handled (empty data, all wins, all losses)
- [ ] Test notebook at `tools/test_metrics.ipynb`
- [ ] Works with James's output format

---

## Thursday Presentation (2 min)

1. Import module: `from cuic_quant.metrics import calculate_all_metrics`
2. Run on backtester output
3. Show metrics dict

---

## week1-database-setup

# Week 1: Database Setup + Polymarket EDA

**Owner:** Dietrich
**Deadline:** Thursday Feb 12
**Priority:** CRITICAL

---

## Your Role

You own Railway PostgreSQL. People give you formatted CSVs, you load them. Wrong format = send it back.

---

## ⚠️ DO NOT WAIT FOR ALFIE'S CSVs — START FRIDAY

**Create dummy CSVs to test your loader script immediately.**

### Dummy sportsbook_matches.csv (5 rows)

| external_id | home_team | away_team | commence_time |
|-------------|-----------|-----------|---------------|
| nba_20260210_lal_bos | Los Angeles Lakers | Boston Celtics | 2026-02-10 19:00:00 |
| nba_20260210_gsw_mia | Golden State Warriors | Miami Heat | 2026-02-10 20:00:00 |
| ... | ... | ... | ... |

### Dummy sportsbook_odds.csv (10 rows - 2 bookmakers per match)

| external_id | bookmaker | home_odds | away_odds |
|-------------|-----------|-----------|-----------|
| nba_20260210_lal_bos | fanduel | 1.95 | 2.05 |
| nba_20260210_lal_bos | draftkings | 1.91 | 2.10 |
| ... | ... | ... | ... |

**Save to:** `data/dummy_matches.csv`, `data/dummy_odds.csv`

Build and test your loader with dummy data Fri-Sat. When Alfie's real CSVs arrive Wednesday, they must match this exact format — plug and play.

---

## Task 1: Database Setup (Fri-Sat)

### How Data Links Together

**Alfie and Max are standardizing on `team_abbr` (LAL, BOS, etc.) so joining is easy:**

```
sportsbook_matches.home_team_abbr ──┐
sportsbook_matches.away_team_abbr ──┼── JOIN ON team_abbr
nba_game_logs.home_team_abbr ───────┤
nba_game_logs.away_team_abbr ───────┤
nba_team_stats.team_abbr ───────────┤
nba_player_stats.team_abbr ─────────┘
```

**To get full game context:**
```sql
SELECT * FROM sportsbook_matches m
JOIN sportsbook_odds o ON m.external_id = o.external_id
JOIN nba_game_logs g ON m.home_team_abbr = g.home_team_abbr
                    AND m.game_date = g.game_date
JOIN nba_team_stats ht ON g.home_team_abbr = ht.team_abbr
JOIN nba_team_stats at ON g.away_team_abbr = at.team_abbr
```

### Tables to Create

**5 tables total** — 2 from Alfie (odds), 3 from Max (NBA stats)

#### Sportsbook Tables (from Alfie)

| Table | Key Columns | Constraints |
|-------|-------------|-------------|
| sportsbook_matches | external_id, home_team, away_team, commence_time | external_id UNIQUE |
| sportsbook_odds | match_id (FK), bookmaker, home_odds, away_odds | FK to matches |

#### NBA Stats Tables (from Max) — MAXIMUM GRANULARITY

**nba_team_stats** — all columns:
```
team_id, team_name, team_abbr, season, games_played, wins, losses, win_pct,
home_wins, home_losses, away_wins, away_losses, ppg, oppg, rpg, apg, spg,
bpg, topg, fg_pct, fg3_pct, ft_pct, off_rating, def_rating, net_rating, pace
```
Constraint: `UNIQUE(team_id, season)`

**nba_player_stats** — all columns:
```
player_id, player_name, team_abbr, season, games_played, games_started,
mpg, ppg, rpg, apg, spg, bpg, topg, fg_pct, fg3_pct, ft_pct, plus_minus, per
```
Constraint: `UNIQUE(player_id, season)`

**nba_game_logs** — MOST IMPORTANT:
```
game_id, game_date, season, home_team_id, home_team_abbr, away_team_id,
away_team_abbr, home_score, away_score, home_win, home_q1, home_q2,
home_q3, home_q4, away_q1, away_q2, away_q3, away_q4
```
Constraint: `game_id UNIQUE`

**Indexes:** Add on foreign keys, game_date, season, team names

---

### CSV Loader Script

**Location:** `scripts/load_csv_to_railway.py`

**CLI:** `python load_csv_to_railway.py <type> <csv_path>`

**Required Functions:**

| Function | Source |
|----------|--------|
| `load_sportsbook_matches(path)` | Alfie |
| `load_sportsbook_odds(path)` | Alfie |
| `load_nba_team_stats(path)` | Max |
| `load_nba_player_stats(path)` | Max |
| `load_nba_game_logs(path)` | Max |

**All loaders must:**
- Handle duplicates with ON CONFLICT
- Print row counts
- Use `DATABASE_URL` env var

---

### Document CSV Formats

**Location:** `docs/reference/csv-formats.md`

Document exact columns, types, and examples for each CSV type. This is the contract.

---

## Task 2: Polymarket EDA (Sat-Wed)

While waiting for CSVs, analyze existing `price_snapshots` data.

### Analysis Areas

| Area | Questions |
|------|-----------|
| Price movement | Mean reversion? Smooth or jumpy? |
| Volatility | Time of day effects? Event proximity? |
| Gap persistence | How long do price gaps last? |

### Deliverable

**Location:** `research/notebooks/analysis/polymarket_eda.ipynb`

**Sections:**
1. Key Findings (bullet points)
2. Visualizations (price paths, volatility, gaps)
3. Intuition (why might this happen?)
4. Questions for team

### STAY IN YOUR LANE

**DO:** Descriptive stats, visualizations, hypothesize
**DON'T:** Build models, create strategies, backtest

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| Alfie | Receives his odds CSVs (2 files) | Mon-Tue |
| Max | Receives his NBA stats CSVs (3 files), validates DB after | Tue-Wed |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/SOPs/modularity-upgrades.md`

**Libraries:**
- psycopg2: https://www.psycopg.org/docs/
- Railway: https://docs.railway.app/databases/postgresql

---

## Done Checklist

**Database:**
- [ ] 5 tables created (2 sportsbook + 3 NBA)
- [ ] Loader script works for all 5 types
- [ ] CSV formats documented

**EDA:**
- [ ] Notebook created
- [ ] 3+ findings documented
- [ ] Visualizations included

---

## Thursday Presentation (3 min)

1. Show tables, run one load (1 min)
2. Show 2-3 Polymarket findings (2 min)

---

## week1-testing-qa

# Week 1: Testing & QA + Meeting Notes

**Owner:** Ismaeel
**Deadline:** Thursday Feb 12
**Priority:** MEDIUM

---

## Your Role

Two responsibilities:
1. **Tester** — verify James's backtester and Ben's metrics work correctly
2. **Meeting Scribe** — record all meetings with Read.ai/Otter and post summaries

**MINIMAL CODING** — mostly running other people's code and documenting results.

---

## ⚠️ DO NOT WAIT FOR JAMES OR BEN — START FRIDAY

**You have zero dependencies. Create test cases and dummy data on Day 1.**

### Dummy Backtester Input (7 columns)

| Column | Type | Example |
|--------|------|---------|
| timestamp | datetime | 2026-01-01 |
| game | str | "Lakers vs Celtics" |
| home_team | str | "Lakers" |
| away_team | str | "Celtics" |
| home_odds | float | 2.0 |
| away_odds | float | 2.0 |
| home_win | int | 1 or 0 |

**Save as:** `data/test_backtest_input.csv` (10 rows, alternating home_win 1/0)

### Dummy Backtester Output (9 columns)

| Column | Type | Example |
|--------|------|---------|
| timestamp | datetime | 2026-01-01 |
| game | str | "Lakers vs Celtics" |
| action | str | "BUY_HOME" or "BUY_AWAY" |
| bet_size | float | 100.0 |
| odds | float | 2.0 |
| outcome | str | "WIN" or "LOSS" |
| pnl | float | 100.0 or -100.0 |
| cumulative_pnl | float | running total |
| bankroll | float | 10000 + cumulative_pnl |

**Save as:** `data/test_backtest_output.csv` (10 rows matching input)

**Create both files Fri-Sat.** When James/Ben deliver, their code must match these formats exactly — any mismatch is a bug.

---

## This Week's Deliverables

### 1. Test James's Backtester

Run these tests as soon as James has code (don't wait for "done"):

**Test 1: Basic Run**
```python
# In tools/backtester.ipynb or a test notebook

# Load test data from Mya
test_data = pd.read_csv('data/test_games.csv')

# Run with simple strategy
def always_home(row, context=None):
    return {'action': 'BUY_HOME', 'confidence': 0.5, 'size': 100}

results = backtest(test_data, always_home)

# Check output
print(f"Trades: {len(results)}")
print(f"Columns: {results.columns.tolist()}")
print(results.head())
```

**Test 2: Does it calculate correctly?**
- Count trades: should match number of games (since always betting)
- Win rate: should be ~55% (matches test data home win rate)
- P&L: wins should be positive, losses negative

**Test 3: Edge Cases**
```python
# Empty data
results = backtest(pd.DataFrame(), always_home)
# Should return empty DataFrame, NOT crash

# Skip strategy
def always_skip(row, context=None):
    return {'action': 'SKIP', 'confidence': 0, 'size': 0}

results = backtest(test_data, always_skip)
# Should have 0 trades
```

### 2. Test Ben's Metrics

Once Ben gives you access (Wed), test:

```python
from cuic_quant.metrics import calculate_all_metrics

# Use James's results
metrics = calculate_all_metrics(results)
print(metrics)

# Check values make sense:
# - total_trades > 0
# - win_rate between 0 and 1
# - sharpe_ratio is a number (not NaN)
# - max_drawdown between 0 and 1
```

### 3. Document All Bugs

Create `team/ismaeel/work/notes/bug-report.md`:

```markdown
# Bug Report - Week 1

## Backtester Bugs

### Bug 1: [Title]
- **Found:** [date]
- **Severity:** High/Medium/Low
- **Steps to reproduce:**
  1. ...
  2. ...
- **Expected:** ...
- **Actual:** ...
- **Reported to:** James
- **Status:** Open/Fixed

### Bug 2: ...

## Metrics Bugs

### Bug 1: ...

## Passed Tests

| Test | Component | Result |
|------|-----------|--------|
| Basic run | Backtester | ✓ Pass |
| Empty data | Backtester | ✓ Pass |
| ... | ... | ... |
```

### 4. Test Checklist

Track what you've tested:

```markdown
# Testing Checklist

## Backtester Tests
- [ ] Can import backtester
- [ ] Can load test data
- [ ] Basic strategy runs
- [ ] Results DataFrame has correct columns
- [ ] Trade count is correct
- [ ] P&L calculation looks right
- [ ] Empty data doesn't crash
- [ ] Skip strategy produces 0 trades
- [ ] Bankroll tracking works

## Metrics Tests
- [ ] Can import metrics module
- [ ] calculate_all_metrics() runs
- [ ] Returns correct keys
- [ ] Values are reasonable
- [ ] Empty data returns zeros (not crash)
```

---

## Who You Work With

| Person | Your Job | When |
|--------|----------|------|
| James | Test his backtester, report bugs | Sat-Mon |
| Ben | Test his metrics, report bugs | Sat-Mon |
| Mya | Get test data from her | Sat-Mon |

---

## Resources

**Required Reading:**
- File structure: `docs/SOPs/file-structure.md`
- Modularity: `docs/SOPs/modularity-upgrades.md`
- Team SOPs: `docs/SOPs/team-sops.md`


**How to Run Notebooks:**
```bash
cd /path/to/project
jupyter lab
# Open tools/backtester.ipynb
```

**How to Report Bugs:**
1. Write exact steps to reproduce
2. Show expected vs actual
3. Tell the owner immediately

**AI Tools:**
- Use Claude: "Is this output correct for a 55% win rate strategy?"

---

## Task 2: Meeting Notes (Ongoing)

### Setup (Friday)

1. Sign up for **Read.ai** (free) or **Otter.ai** (free tier)
2. Connect to your calendar / meeting apps
3. Test it on a short call to make sure transcription works

### For Every Meeting

1. **Start recording** at beginning of meeting
2. After meeting, export the AI summary
3. Create a markdown file in the repo

### Meeting Notes Location

**Save to:** `docs/meetings/YYYY-MM-DD-<topic>.md`

**Format:**
```markdown
# Meeting: [Topic]

**Date:** YYYY-MM-DD
**Attendees:** [list]
**Duration:** X minutes

## Key Decisions

- Decision 1
- Decision 2

## Action Items

| Owner | Task | Deadline |
|-------|------|----------|
| Name | Task description | Date |

## Discussion Summary

[2-3 paragraph summary of main topics discussed]

## Raw Notes

[Paste AI-generated summary here]
```

### Thursday Meeting Notes

The Thursday presentation meeting is especially important — capture:
- What each person presented
- Any blockers raised
- Decisions made
- Action items for next week

---

## Done Checklist

**Testing:**
- [ ] Got test data from Mya
- [ ] Ran basic backtester tests
- [ ] Ran edge case tests
- [ ] Tested metrics module
- [ ] Documented all bugs found
- [ ] Reported bugs to owners
- [ ] Testing checklist completed

**Meeting Notes:**
- [ ] Read.ai or Otter.ai set up
- [ ] Test recording works
- [ ] Thursday meeting notes posted to `docs/meetings/`

---

## Thursday Presentation (1 min)

1. How many tests run, how many bugs found
2. Confirm backtester and metrics are working
3. Confirm meeting notes system is set up

---

## week1-backtester-core

# Week 1: Backtester Core Engine

**Owner:** James
**Deadline:** Thursday Feb 12
**Priority:** CRITICAL — all strategies run through this

---

## Your Role

Build THE backtester. Every model and strategy will be evaluated using your code.

---

## ⚠️ DO NOT WAIT FOR DATABASE — START FRIDAY

**You have zero dependencies. Build and test your entire backtester against dummy data.**

Create this dummy input DataFrame on Friday and develop against it:

| Column | Example Values |
|--------|----------------|
| timestamp | 2026-01-01, 2026-01-02, ... |
| game | "Lakers vs Celtics", ... |
| home_team | "Lakers", "Warriors", ... |
| away_team | "Celtics", "Heat", ... |
| home_odds | 1.95, 2.10, ... |
| away_odds | 2.05, 1.90, ... |
| home_win | 1, 0, 1, 0, ... |

**Save as:** `data/dummy_backtest_input.csv` (20+ rows)

Mya is also creating `data/test_games.csv` with the same format — get it from her Saturday and verify your code works with both files.

---

## Output Format (Ben Depends On This)

Your `backtest()` function MUST return a DataFrame with EXACTLY these columns:

| Column | Type | Description |
|--------|------|-------------|
| timestamp | datetime | When trade happened |
| game | str | "Home vs Away" |
| action | str | 'BUY_HOME' or 'BUY_AWAY' |
| bet_size | float | Dollars bet |
| odds | float | Decimal odds used |
| outcome | str | 'WIN' or 'LOSS' |
| pnl | float | Profit/loss for this trade |
| cumulative_pnl | float | Running total P&L |
| bankroll | float | Current bankroll after trade |

---

## Required Functions

### 1. `load_backtest_data(start_date, end_date) -> pd.DataFrame`

**Location:** `tools/backtester.ipynb`

**Parameters:**
- `start_date`: str, format "YYYY-MM-DD"
- `end_date`: str, format "YYYY-MM-DD"

**Returns:** DataFrame with columns:
- `timestamp`, `game`, `home_team`, `away_team`
- `home_odds`, `away_odds` (decimal)
- `home_win` (1 or 0, actual outcome)

**Flow:**
1. Connect to Railway using `DATABASE_URL`
2. Query sportsbook_matches JOIN sportsbook_odds
3. Return sorted by timestamp

---

### 2. `backtest(data, strategy_fn, initial_bankroll=10000) -> pd.DataFrame`

**Location:** `tools/backtester.ipynb`

**Parameters:**
- `data`: DataFrame from `load_backtest_data()`
- `strategy_fn`: Function matching strategy interface
- `initial_bankroll`: float, starting dollars

**Returns:** DataFrame with 9 columns (see Output Format above)

**Flow:**
1. Initialize: `bankroll = initial_bankroll`, `cumulative_pnl = 0`, `trades = []`
2. For each row in data:
   - Call `signal = strategy_fn(row)`
   - If SKIP, continue
   - Cap bet_size at current bankroll
   - Determine outcome based on action vs home_win
   - Calculate pnl (win: `bet_size * (odds - 1)`, loss: `-bet_size`)
   - Update cumulative_pnl, bankroll
   - Append trade dict to trades
3. Return `pd.DataFrame(trades)`

---

### 3. Strategy Interface (document in `docs/reference/strategy-interface.md`)

**Function signature:**
```
strategy_fn(row: pd.Series, context: dict = None) -> dict
```

**Input row columns:** timestamp, game, home_team, away_team, home_odds, away_odds

**Output dict keys:**
- `action`: 'BUY_HOME' | 'BUY_AWAY' | 'SKIP'
- `confidence`: float 0-1
- `size`: float (dollars)
- `reason`: str (optional)

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| Ben | He builds metrics against your output format | Coordinate daily |
| Ismaeel | He tests your backtester | Give him access Tue |
| Mya | She creates test data for you | Get test data Sat |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/SOPs/modularity-upgrades.md`

**Libraries:**
- pandas: https://pandas.pydata.org/docs/
- SQLAlchemy: https://docs.sqlalchemy.org/

**Reference:**
- sports-betting library: https://github.com/georgedouzas/sports-betting
- Backtrader: https://www.backtrader.com/docu/

---

## Done Checklist

- [ ] `tools/backtester.ipynb` created
- [ ] `load_backtest_data()` connects to Railway
- [ ] `backtest()` returns correct 9-column DataFrame
- [ ] Strategy interface documented
- [ ] Tested with example strategy

---

## Thursday Presentation (2 min)

1. Run backtester end-to-end
2. Show results DataFrame columns match spec
3. Show P&L and win rate

---

## week1-data-validation

# Week 1: NBA Stats Collection

**Owner:** Max
**Deadline:** Thursday Feb 12
**Priority:** CRITICAL — fundamental data for all models

---

## Your Role

Collect **every NBA stat possible** at maximum granularity. You and Alfie are the two data collectors — he gets odds, you get NBA stats.

---

## ⚠️ START COLLECTING FRIDAY — DON'T WAIT

**You have zero dependencies. Start pulling NBA data Friday.**

---

## ⚠️ STANDARDIZE FOR MATCHING — COORDINATE WITH ALFIE

**All your CSVs must use `team_abbr` (3-letter code) as the standard team identifier.**

Alfie's odds data will also use `team_abbr`. This lets Dietrich join everything easily.

### Standard Team Abbreviations (use EXACTLY these)

| team_abbr | team_name |
|-----------|-----------|
| ATL | Atlanta Hawks |
| BOS | Boston Celtics |
| BKN | Brooklyn Nets |
| CHA | Charlotte Hornets |
| CHI | Chicago Bulls |
| CLE | Cleveland Cavaliers |
| DAL | Dallas Mavericks |
| DEN | Denver Nuggets |
| DET | Detroit Pistons |
| GSW | Golden State Warriors |
| HOU | Houston Rockets |
| IND | Indiana Pacers |
| LAC | Los Angeles Clippers |
| LAL | Los Angeles Lakers |
| MEM | Memphis Grizzlies |
| MIA | Miami Heat |
| MIL | Milwaukee Bucks |
| MIN | Minnesota Timberwolves |
| NOP | New Orleans Pelicans |
| NYK | New York Knicks |
| OKC | Oklahoma City Thunder |
| ORL | Orlando Magic |
| PHI | Philadelphia 76ers |
| PHX | Phoenix Suns |
| POR | Portland Trail Blazers |
| SAC | Sacramento Kings |
| SAS | San Antonio Spurs |
| TOR | Toronto Raptors |
| UTA | Utah Jazz |
| WAS | Washington Wizards |

---

## Scope: MAXIMUM GRANULARITY

Pull **every stat available** from the 2021-22 season onwards (when Polymarket started NBA markets).

**Seasons to collect:** 2021-22, 2022-23, 2023-24, 2024-25 (current)

---

## Data to Collect

### Team Stats (`data/nba_team_stats.csv`)

| Column | Description |
|--------|-------------|
| team_id | NBA team ID |
| team_name | Full team name |
| team_abbr | 3-letter abbreviation |
| season | e.g., "2024-25" |
| games_played | Games played |
| wins | Total wins |
| losses | Total losses |
| win_pct | Win percentage |
| home_wins | Home wins |
| home_losses | Home losses |
| away_wins | Away wins |
| away_losses | Away losses |
| ppg | Points per game |
| oppg | Opponent points per game |
| rpg | Rebounds per game |
| apg | Assists per game |
| spg | Steals per game |
| bpg | Blocks per game |
| topg | Turnovers per game |
| fg_pct | Field goal % |
| fg3_pct | 3-point % |
| ft_pct | Free throw % |
| off_rating | Offensive rating |
| def_rating | Defensive rating |
| net_rating | Net rating |
| pace | Pace |

### Player Stats (`data/nba_player_stats.csv`)

| Column | Description |
|--------|-------------|
| player_id | NBA player ID |
| player_name | Full name |
| team_abbr | Current team |
| season | e.g., "2024-25" |
| games_played | Games played |
| games_started | Games started |
| mpg | Minutes per game |
| ppg | Points per game |
| rpg | Rebounds per game |
| apg | Assists per game |
| spg | Steals per game |
| bpg | Blocks per game |
| topg | Turnovers per game |
| fg_pct | Field goal % |
| fg3_pct | 3-point % |
| ft_pct | Free throw % |
| plus_minus | Plus/minus |
| per | Player efficiency rating |

### Game Logs (`data/nba_game_logs.csv`) — MOST IMPORTANT

| Column | Description |
|--------|-------------|
| game_id | Unique game ID |
| game_date | Date of game |
| season | e.g., "2024-25" |
| home_team_id | Home team ID |
| home_team_abbr | Home team abbreviation |
| away_team_id | Away team ID |
| away_team_abbr | Away team abbreviation |
| home_score | Home team final score |
| away_score | Away team final score |
| home_win | 1 if home won, 0 if away won |
| home_q1 | Home Q1 score |
| home_q2 | Home Q2 score |
| home_q3 | Home Q3 score |
| home_q4 | Home Q4 score |
| away_q1 | Away Q1 score |
| away_q2 | Away Q2 score |
| away_q3 | Away Q3 score |
| away_q4 | Away Q4 score |

---

## Required Script

**Location:** `scripts/collect_nba_stats.py`

**Functions:**
- `collect_team_stats(seasons) -> pd.DataFrame`
- `collect_player_stats(seasons) -> pd.DataFrame`
- `collect_game_logs(seasons) -> pd.DataFrame`
- `save_all_stats(output_dir="data")`

**Flow:**
1. Loop through seasons
2. Pull data from nba_api
3. Handle rate limits (sleep between requests)
4. Save to CSV in Dietrich's format

---

## Resources for NBA Data

**Primary: nba_api (Python)**
- Repo: https://github.com/swar/nba_api
- Docs: https://github.com/swar/nba_api/tree/master/docs
- Examples: https://github.com/swar/nba_api/tree/master/docs/examples

**Key Endpoints:**
```
from nba_api.stats.endpoints import (
    leaguegamefinder,      # Game logs
    teamyearbyyearstats,   # Team season stats
    leaguedashteamstats,   # Team advanced stats
    leaguedashplayerstats, # Player stats
    playergamelog,         # Player game logs
)
```

**Rate Limiting:**
- Add `time.sleep(0.6)` between API calls
- NBA blocks aggressive scraping

**Alternative Sources (if nba_api fails):**
- Basketball Reference: https://www.basketball-reference.com/
- NBA Stats: https://www.nba.com/stats/

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| Dietrich | Give him your 3 NBA CSVs | Tue-Wed |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/SOPs/modularity-upgrades.md`
- `docs/reference/csv-formats.md`

**Libraries:**
- nba_api: https://github.com/swar/nba_api
- pandas: https://pandas.pydata.org/docs/

---

## Done Checklist

- [ ] Script at `scripts/collect_nba_stats.py`
- [ ] `data/nba_team_stats.csv` with 4 seasons (120 rows = 30 teams × 4 seasons)
- [ ] `data/nba_player_stats.csv` with 4 seasons (2000+ rows)
- [ ] `data/nba_game_logs.csv` with 4 seasons (5000+ rows)
- [ ] CSVs match Dietrich's format
- [ ] CSVs delivered to Dietrich

---

## Thursday Presentation (2 min)

1. Show row counts for all 3 CSVs (30 sec)
2. Show date range coverage (30 sec)
3. Show sample data from game_logs (1 min)

---

## week1-data-qa-liaison

# Week 1: Daily Coordinator + Research

**Owner:** Miran
**Deadline:** Thursday Feb 12
**Priority:** MEDIUM

---

## Your Role

Two tasks:
1. **Daily Coordinator** — check in with everyone, send Tan a daily progress summary
2. **Research** — find and summarize sports betting / Polymarket papers

**NO CODING** — this is communication and research work.

---

## Task 1: Daily Coordination (Ongoing)

### Daily Check-ins

Message each person once per day (Slack/Discord) and ask:
- "How's your task going?"
- "Any blockers or issues?"
- "On track for Thursday?"

### Daily Report to Tan

**Update by 6pm each day** — fill in the Daily Status table in CURRENT_WEEK.md

**Location:** `team/CURRENT_WEEK.md` → "Daily Status" section

**How to update:**
1. Open `team/CURRENT_WEEK.md`
2. Find today's date table
3. Fill in each person's row with status emoji and notes

**Status emojis:**
- ✅ On track
- ⏳ In progress
- ❌ Blocked
- ⚠️ At risk

**Example:**
| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | NBA data pulling, 2 seasons done |
| Alfie | ❌ | OddsHarvester install failing, trying Docker |

Also message Tan directly with anything urgent.

### Who to Check In With

| Person | Their Task |
|--------|------------|
| Alfie | OddsHarvester + odds CSVs |
| Max | NBA stats collection |
| Dietrich | Database tables + Polymarket EDA |
| James | Backtester engine |
| Ben | Metrics module |
| Mya | Test data generator + sportsbook EDA |
| Ismaeel | Testing + meeting notes |
| Vansheeka | Data quality analysis |

---

## Task 2: Research Papers (Sat-Wed)

### Find 3-5 Papers On:

- Sports betting market efficiency
- Prediction market pricing / Polymarket
- Arbitrage in betting markets
- Machine learning for sports prediction
- Kelly criterion applications

### Where to Search

- Google Scholar: https://scholar.google.com/
- arXiv: https://arxiv.org/ (search "sports betting", "prediction markets")
- SSRN: https://www.ssrn.com/

### Deliverable

**Location:** `research/papers/paper-summaries.md`

**Format for each paper:**
```markdown
## Paper 1: [Title]

**Authors:** [names]
**Year:** [year]
**Link:** [url]

### Key Idea (2-3 sentences)
What is this paper about? What problem does it solve?

### Relevant Findings
- Finding 1
- Finding 2
- Finding 3

### How We Could Use This
How might this apply to our project?

---
```

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`

**Research Tools:**
- Google Scholar: https://scholar.google.com/
- Semantic Scholar: https://www.semanticscholar.org/
- arXiv quantitative finance: https://arxiv.org/list/q-fin/recent

---

## Done Checklist

**Daily Coordination:**
- [ ] Check in with all 8 team members daily
- [ ] Daily report posted by 6pm
- [ ] Urgent issues escalated to Tan

**Research:**
- [ ] 3-5 papers found
- [ ] Summaries written in `research/papers/paper-summaries.md`
- [ ] Key findings highlighted

---

## Thursday Presentation (2 min)

1. Summary of week's progress/blockers (1 min)
2. Top 2 interesting paper findings (1 min)

---

## week1-test-data-generator

# Week 1: Test Data Generator + Sportsbook EDA

**Owner:** Mya
**Deadline:** Thursday Feb 12
**Priority:** HIGH

---

## Your Role

Two tasks this week:
1. Create synthetic test data for James/Ismaeel (Fri-Sat)
2. Analyze Alfie's sportsbook odds data (Sat-Wed)

---

## ⚠️ TASK 1 IS BLOCKING OTHERS — DELIVER FRIDAY

**James cannot start until you give him `data/test_games.csv`. Build it Friday morning, send it to him Friday afternoon.**

---

## Task 1: Test Data Generator (Fri-Sat)

### Input Format (James Needs This EXACTLY)

| Column | Type | Description |
|--------|------|-------------|
| timestamp | datetime | Game time |
| game | str | "Home vs Away" |
| home_team | str | Home team name |
| away_team | str | Away team name |
| home_odds | float | Decimal odds (1.5-3.0 range) |
| away_odds | float | Decimal odds (1.5-3.0 range) |
| home_win | int | 1 if home won, 0 if away won |

### Required Functions

**Location:** `tools/test_data_generator.py`

#### 1. `generate_test_data(n_games=100, start_date="2026-01-01", home_win_rate=0.55, seed=42) -> pd.DataFrame`

**Parameters:**
- `n_games`: int, number of games
- `start_date`: str, start date
- `home_win_rate`: float, probability home wins
- `seed`: int, for reproducibility

**Flow:**
1. Set random seed
2. Create team list (use real NBA team names)
3. For each game:
   - Pick random home/away teams
   - Determine outcome based on home_win_rate
   - Generate odds (slightly favor eventual winner)
   - Create row with all 7 columns
4. Return DataFrame

#### 2. `generate_perfect_test(n_games=20) -> pd.DataFrame`

**Purpose:** Deterministic test data for verifying backtester logic

**Rules:**
- Even-indexed games: home wins
- Odd-indexed games: away wins
- All odds = 2.0 (even money)

#### 3. `generate_edge_cases() -> dict`

**Returns:** Dict with keys:
- `empty`: Empty DataFrame
- `single_game`: 1 game
- `all_home_wins`: 20 games, home_win_rate=1.0
- `all_away_wins`: 20 games, home_win_rate=0.0

### Output File

Save default test data: `data/test_games.csv`

---

## Task 2: Sportsbook Odds EDA (Sat-Wed)

**Get Alfie's CSV data Tuesday/Wednesday and analyze it.**

This is parallel to Dietrich's Polymarket EDA — you both produce independent reports on your data sources before we combine them.

### Analysis Areas

| Area | Questions |
|------|-----------|
| Odds distribution | What's the typical range? Any outliers? |
| Bookmaker comparison | Do different bookmakers offer different odds? |
| Home vs away | Is there a home favorite bias? |
| Overround analysis | How much margin do bookmakers take? |
| Time patterns | Do odds change closer to game time? |

### Deliverable

**Location:** `research/notebooks/analysis/sportsbook_eda.ipynb`

**Sections:**
1. Key Findings (bullet points)
2. Visualizations (odds distributions, bookmaker comparison, overround)
3. Intuition (why might this happen?)
4. Questions for team

### STAY IN YOUR LANE

**DO:** Descriptive stats, visualizations, hypothesize
**DON'T:** Build models, create strategies, backtest

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| James | Send him test_games.csv | **Friday** |
| Ismaeel | He uses your test data | Tue |
| Alfie | Get his CSVs for EDA | Sat-Mon |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`

**Libraries:**
- pandas: https://pandas.pydata.org/docs/
- numpy.random: https://numpy.org/doc/stable/reference/random/
- matplotlib: https://matplotlib.org/stable/gallery/

---

## Done Checklist

**Test Data Generator:**
- [ ] Script at `tools/test_data_generator.py`
- [ ] `generate_test_data()` produces correct format
- [ ] `generate_perfect_test()` for deterministic testing
- [ ] `generate_edge_cases()` for edge case testing
- [ ] `data/test_games.csv` created and sent to James **Friday**

**Sportsbook EDA:**
- [ ] Notebook created at `research/notebooks/analysis/sportsbook_eda.ipynb`
- [ ] 3+ findings documented
- [ ] Visualizations included

---

## Thursday Presentation (3 min)

1. Show test_games.csv, confirm James/Ismaeel used it (1 min)
2. Show 2-3 sportsbook findings with visualizations (2 min)

---

## oddsharvester-integration

# OddsHarvester Integration Plan

**Date:** 2025-02-04
**Author:** Tan
**Status:** Ready for Implementation

---

## Executive Summary

Replace The Odds API with [OddsHarvester](https://github.com/jordantete/OddsHarvester) for sports betting odds collection. OddsHarvester is a free, open-source scraper for oddsportal.com that provides historical and upcoming odds across multiple bookmakers.

**Key Decision:** Build a data warehouse architecture mirroring the existing Polymarket infrastructure, enabling cross-platform analysis between prediction markets and traditional sportsbooks.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Database Schema](#2-database-schema)
3. [Component Specifications](#3-component-specifications)
4. [Unified Query Interface](#4-unified-query-interface)
5. [Implementation Tasks](#5-implementation-tasks)
6. [Technical Decisions](#6-technical-decisions)

---

## 1. Architecture Overview

### System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                       CUIC Quant Data Layer                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  COLLECTION LAYER                                                   │
│  ┌─────────────────────────┐    ┌─────────────────────────┐        │
│  │ PolymarketCollector     │    │ OddsHarvesterCollector  │        │
│  │ (existing)              │    │ (NEW)                   │        │
│  └───────────┬─────────────┘    └───────────┬─────────────┘        │
│              │                              │                       │
│              └──────────┬───────────────────┘                       │
│                         ▼                                           │
│              ┌─────────────────────┐                                │
│              │ CollectionScheduler │  (EXTEND existing)             │
│              │ - APScheduler       │                                │
│              │ - 8 parallel workers│                                │
│              │ - Proxy rotation    │                                │
│              └─────────────────────┘                                │
│                                                                     │
│  STORAGE LAYER                                                      │
│  ┌─────────────────────────┐    ┌─────────────────────────┐        │
│  │ polymarket.db           │    │ sports_odds.db          │        │
│  │ (existing)              │    │ (NEW)                   │        │
│  │ - MarketSnapshot        │    │ - matches               │        │
│  │ - PricePoint            │    │ - odds_snapshots        │        │
│  │ - CollectionRun         │    │ - sports, leagues       │        │
│  └───────────┬─────────────┘    └───────────┬─────────────┘        │
│              │                              │                       │
│              └──────────┬───────────────────┘                       │
│                         ▼                                           │
│  QUERY LAYER                                                        │
│  ┌─────────────────────────────────────────────────────────┐       │
│  │ UnifiedOddsClient                                       │       │
│  │ - Cross-platform queries                                │       │
│  │ - Market linking (Polymarket ↔ Sports)                  │       │
│  │ - Arbitrage detection                                   │       │
│  │ - DataFrame output for notebooks                        │       │
│  └─────────────────────────────────────────────────────────┘       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### File Structure

```
src/cuic_quant/
├── data/
│   ├── polymarket_client.py      # existing
│   ├── kalshi_client.py          # existing
│   ├── odds_api.py               # DEPRECATED - keep for reference
│   └── oddsharvester_client.py   # NEW - CLI wrapper
│
├── collector/
│   ├── __init__.py
│   ├── polymarket_collector.py   # existing
│   ├── oddsharvester_collector.py # NEW
│   └── scheduler.py              # EXTEND - add sports odds jobs
│
├── database/
│   ├── models.py                 # EXTEND - add sports odds models
│   ├── connection.py             # EXTEND - multi-db support
│   └── repositories/
│       ├── __init__.py
│       ├── market_repo.py        # existing (Polymarket)
│       └── sports_odds_repo.py   # NEW
│
└── analysis/
    └── unified_client.py         # NEW - cross-platform queries

data/
├── polymarket.db                 # existing
└── sports_odds.db                # NEW

configs/
└── oddsharvester/
    ├── proxies.txt               # proxy list for rotation
    └── leagues.yaml              # league configurations
```

---

## 2. Database Schema

### Sports Odds Database (`sports_odds.db`)

```sql
-- Reference tables (sport-agnostic design)

CREATE TABLE sports (
    id TEXT PRIMARY KEY,              -- 'basketball', 'football'
    name TEXT NOT NULL,               -- 'Basketball', 'Football'
    oddsharvester_key TEXT NOT NULL,  -- CLI flag: 'basketball'
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE leagues (
    id TEXT PRIMARY KEY,              -- 'nba', 'premier-league'
    sport_id TEXT NOT NULL REFERENCES sports(id),
    name TEXT NOT NULL,               -- 'NBA', 'Premier League'
    country TEXT,                     -- 'USA', 'England'
    oddsharvester_key TEXT NOT NULL,  -- CLI flag: 'usa-nba'
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bookmakers (
    id TEXT PRIMARY KEY,              -- 'pinnacle', 'bet365'
    name TEXT NOT NULL,               -- 'Pinnacle', 'Bet365'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Core data tables

CREATE TABLE matches (
    id TEXT PRIMARY KEY,              -- 'nba_20240115_lakers_celtics'
    league_id TEXT NOT NULL REFERENCES leagues(id),
    home_team TEXT NOT NULL,
    away_team TEXT NOT NULL,
    commence_time TIMESTAMP NOT NULL,
    -- Results (populated after match completes)
    home_score INTEGER,
    away_score INTEGER,
    completed BOOLEAN DEFAULT FALSE,
    -- Metadata
    oddsharvester_url TEXT,           -- source URL for debugging
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE odds_snapshots (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    match_id TEXT NOT NULL REFERENCES matches(id),
    bookmaker_id TEXT NOT NULL REFERENCES bookmakers(id),
    market TEXT NOT NULL,             -- '1x2', 'over_under', 'spread', 'asian_handicap'
    outcome TEXT NOT NULL,            -- 'home', 'away', 'over_210.5', 'home_-4.5'
    line REAL,                        -- NULL for 1x2, value for spreads/totals
    odds REAL NOT NULL,               -- decimal odds
    odds_type TEXT DEFAULT 'current', -- 'opening', 'closing', 'current'
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE collection_runs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    collection_type TEXT NOT NULL,    -- 'backfill', 'upcoming', 'results'
    sport_id TEXT REFERENCES sports(id),
    league_id TEXT REFERENCES leagues(id),
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    status TEXT DEFAULT 'running',    -- 'running', 'completed', 'failed', 'partial'
    matches_collected INTEGER DEFAULT 0,
    odds_collected INTEGER DEFAULT 0,
    error_message TEXT,
    config_json TEXT                  -- store job config for debugging
);

-- Linking table for Polymarket correlation

CREATE TABLE market_links (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    polymarket_id TEXT NOT NULL,      -- from polymarket.db
    match_id TEXT NOT NULL REFERENCES matches(id),
    confidence REAL,                  -- 0-1 match confidence score
    link_type TEXT DEFAULT 'auto',    -- 'auto', 'manual'
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    verified_at TIMESTAMP,
    UNIQUE(polymarket_id, match_id)
);

-- Performance indexes

CREATE INDEX idx_matches_league ON matches(league_id);
CREATE INDEX idx_matches_time ON matches(commence_time);
CREATE INDEX idx_matches_teams ON matches(home_team, away_team);
CREATE INDEX idx_odds_match ON odds_snapshots(match_id);
CREATE INDEX idx_odds_market ON odds_snapshots(market);
CREATE INDEX idx_odds_bookmaker ON odds_snapshots(bookmaker_id);
CREATE INDEX idx_odds_scraped ON odds_snapshots(scraped_at);
CREATE INDEX idx_links_poly ON market_links(polymarket_id);
CREATE INDEX idx_links_match ON market_links(match_id);
```

### Initial Data Seeds

```sql
-- Sports
INSERT INTO sports (id, name, oddsharvester_key) VALUES
('basketball', 'Basketball', 'basketball');

-- Leagues (start with NBA, expandable)
INSERT INTO leagues (id, sport_id, name, country, oddsharvester_key) VALUES
('nba', 'basketball', 'NBA', 'USA', 'usa-nba'),
('ncaab', 'basketball', 'NCAA Basketball', 'USA', 'usa-ncaa-basketball');
```

---

## 3. Component Specifications

### 3.1 OddsHarvesterClient

**Purpose:** Wrapper around the `oddsharvester` CLI tool.

**File:** `src/cuic_quant/data/oddsharvester_client.py`

```python
from dataclasses import dataclass
from datetime import date
from pathlib import Path
import subprocess
import json
from typing import Iterator

@dataclass
class ScrapedMatch:
    """Raw match data from OddsHarvester."""
    home_team: str
    away_team: str
    commence_time: str
    league: str
    url: str

@dataclass
class ScrapedOdds:
    """Raw odds data from OddsHarvester."""
    match_url: str
    bookmaker: str
    market: str
    outcome: str
    line: float | None
    odds: float
    odds_type: str  # 'opening' or 'closing'

class OddsHarvesterClient:
    """Wrapper for oddsharvester CLI."""

    def __init__(
        self,
        headless: bool = True,
        proxy: str | None = None,
        output_dir: Path | None = None,
    ):
        self.headless = headless
        self.proxy = proxy
        self.output_dir = output_dir or Path("/tmp/oddsharvester")
        self.output_dir.mkdir(parents=True, exist_ok=True)

    def scrape_upcoming(
        self,
        sport: str,
        league: str,
        markets: list[str],
        days_ahead: int = 7,
    ) -> Path:
        """Scrape upcoming matches. Returns path to JSON output."""
        ...

    def scrape_historic(
        self,
        sport: str,
        league: str,
        season: str,
        markets: list[str],
    ) -> Path:
        """Scrape historical season data. Returns path to JSON output."""
        ...

    def parse_output(self, output_path: Path) -> Iterator[tuple[ScrapedMatch, list[ScrapedOdds]]]:
        """Parse JSON output into dataclasses."""
        ...
```

### 3.2 OddsHarvesterCollector

**Purpose:** Orchestrates scraping and database persistence.

**File:** `src/cuic_quant/collector/oddsharvester_collector.py`

```python
class OddsHarvesterCollector:
    """Collects sports odds data using OddsHarvester."""

    def __init__(
        self,
        db_path: str | Path = "data/sports_odds.db",
        parallel: int = 8,
        proxies: list[str] | None = None,
        headless: bool = True,
    ):
        self.db_path = Path(db_path)
        self.parallel = parallel
        self.proxies = proxies or []
        self.headless = headless
        self._init_db()

    def backfill(
        self,
        sport: str,
        league: str,
        seasons: list[str],
        markets: list[str] | None = None,
        resume: bool = True,
        on_progress: Callable[[Progress], None] | None = None,
    ) -> CollectionResult:
        """
        Backfill historical data for multiple seasons.

        Args:
            sport: Sport key (e.g., 'basketball')
            league: League key (e.g., 'nba')
            seasons: List of seasons ['2021-2022', '2022-2023', ...]
            markets: Markets to collect (default: all available)
            resume: Skip already-collected data
            on_progress: Callback for progress updates

        Returns:
            CollectionResult with statistics
        """
        ...

    def collect_upcoming(
        self,
        sport: str,
        league: str,
        days_ahead: int = 7,
        markets: list[str] | None = None,
    ) -> CollectionResult:
        """Collect upcoming match odds."""
        ...

    def collect_results(
        self,
        sport: str,
        league: str,
        start_date: date | None = None,
    ) -> CollectionResult:
        """Update match results for completed games."""
        ...

    def get_gaps(
        self,
        sport: str,
        league: str,
    ) -> dict[str, list[str]]:
        """Find missing data in collection."""
        ...

    def status(self) -> dict:
        """Get collection statistics."""
        ...
```

### 3.3 SportsOddsRepository

**Purpose:** Query interface for sports odds database.

**File:** `src/cuic_quant/database/repositories/sports_odds_repo.py`

```python
class SportsOddsRepository:
    """Repository for querying sports odds data."""

    def __init__(self, db_path: str | Path = "data/sports_odds.db"):
        self.db_path = Path(db_path)
        self.engine = create_engine(f"sqlite:///{db_path}")

    # === DataFrame Methods (for notebooks) ===

    def get_odds_df(
        self,
        league: str | None = None,
        start_date: date | None = None,
        end_date: date | None = None,
        markets: list[str] | None = None,
        bookmakers: list[str] | None = None,
    ) -> pd.DataFrame:
        """Get odds data as DataFrame."""
        ...

    def get_matches_df(
        self,
        league: str | None = None,
        season: str | None = None,
        completed_only: bool = False,
    ) -> pd.DataFrame:
        """Get matches as DataFrame."""
        ...

    def get_best_odds_df(
        self,
        match_id: str | None = None,
        league: str | None = None,
        market: str = "1x2",
    ) -> pd.DataFrame:
        """Get best odds across bookmakers."""
        ...

    def get_odds_history_df(
        self,
        match_id: str,
        market: str | None = None,
    ) -> pd.DataFrame:
        """Get odds movement over time for a match."""
        ...

    # === Listing Methods ===

    def list_sports(self) -> list[str]:
        """List available sports."""
        ...

    def list_leagues(self, sport: str | None = None) -> list[str]:
        """List available leagues."""
        ...

    def list_bookmakers(self) -> list[str]:
        """List available bookmakers."""
        ...

    def list_markets(self) -> list[str]:
        """List available market types."""
        ...

    # === Statistics ===

    def get_collection_stats(self) -> dict:
        """Get comprehensive collection statistics."""
        ...
```

---

## 4. Unified Query Interface

### UnifiedOddsClient

**Purpose:** Cross-platform queries joining Polymarket and sports odds data.

**File:** `src/cuic_quant/analysis/unified_client.py`

```python
class UnifiedOddsClient:
    """Unified interface for Polymarket + sports betting odds."""

    def __init__(
        self,
        polymarket_db: str | Path = "data/polymarket.db",
        sports_odds_db: str | Path = "data/sports_odds.db",
    ):
        self.poly_repo = MarketRepository(polymarket_db)
        self.sports_repo = SportsOddsRepository(sports_odds_db)
        self.sports_engine = create_engine(f"sqlite:///{sports_odds_db}")

    # === Market Linking ===

    def auto_link_markets(
        self,
        confidence_threshold: float = 0.85,
        sport: str | None = None,
        league: str | None = None,
    ) -> int:
        """
        Automatically link Polymarket markets to sports matches.
        Uses fuzzy matching on team names + date proximity.
        Returns number of links created.
        """
        ...

    def suggest_links(
        self,
        unlinked_only: bool = True,
        limit: int = 50,
    ) -> pd.DataFrame:
        """Get suggested links for manual verification."""
        ...

    def verify_link(
        self,
        polymarket_id: str,
        match_id: str,
        correct: bool = True,
    ) -> None:
        """Manually verify or reject a suggested link."""
        ...

    def get_linked_markets(
        self,
        sport: str | None = None,
        league: str | None = None,
        start_date: date | None = None,
        end_date: date | None = None,
        verified_only: bool = False,
    ) -> pd.DataFrame:
        """
        Get linked markets with data from both platforms.

        Returns DataFrame with columns:
        - match_id, polymarket_id
        - home_team, away_team, commence_time
        - poly_yes_price, poly_no_price
        - best_home_odds, best_away_odds, best_bookmaker
        - implied_diff (Polymarket vs book implied probability)
        """
        ...

    # === Cross-Platform Analysis ===

    def find_cross_arbitrage(
        self,
        sport: str | None = None,
        league: str | None = None,
        min_edge_pct: float = 1.0,
    ) -> pd.DataFrame:
        """
        Find arbitrage opportunities between Polymarket and bookmakers.

        Returns DataFrame with columns:
        - match_id, polymarket_id
        - home_team, away_team
        - poly_price, book_odds, bookmaker
        - edge_pct
        - optimal_stakes (dict)
        """
        ...

    def compare_closing_prices(
        self,
        league: str,
        season: str | None = None,
        start_date: date | None = None,
        end_date: date | None = None,
    ) -> pd.DataFrame:
        """
        Compare Polymarket closing prices vs bookmaker closing odds.

        Returns DataFrame with:
        - match details
        - poly_closing, book_closing
        - actual_outcome
        - poly_correct, book_correct (boolean)
        - brier_poly, brier_book (Brier scores)
        """
        ...

    def get_calibration_data(
        self,
        league: str,
        source: str = "both",  # 'polymarket', 'bookmakers', 'both'
        bins: int = 10,
    ) -> pd.DataFrame:
        """
        Get calibration data for probability accuracy analysis.

        Returns DataFrame with:
        - probability_bin (0.0-0.1, 0.1-0.2, ...)
        - predicted_prob (bin midpoint)
        - actual_win_rate
        - count
        - source
        """
        ...
```

### Example Notebook Usage

```python
# research/notebooks/cross_platform_analysis.ipynb

from cuic_quant.analysis import UnifiedOddsClient
import pandas as pd
import matplotlib.pyplot as plt

# Initialize
client = UnifiedOddsClient()

# Auto-link Polymarket markets to NBA games
links_created = client.auto_link_markets(
    sport="basketball",
    league="nba",
    confidence_threshold=0.85
)
print(f"Created {links_created} market links")

# Get linked data
df = client.get_linked_markets(
    league="nba",
    start_date="2024-01-01",
    end_date="2024-03-01"
)

# Analyze price differences
df['poly_implied'] = df['poly_yes_price']
df['book_implied'] = 1 / df['best_home_odds']
df['diff'] = df['poly_implied'] - df['book_implied']

# Visualize
fig, ax = plt.subplots(figsize=(10, 6))
df['diff'].hist(bins=30, ax=ax)
ax.axvline(0, color='red', linestyle='--')
ax.set_xlabel('Implied Probability Difference (Poly - Book)')
ax.set_ylabel('Frequency')
ax.set_title('Polymarket vs Bookmaker Pricing')
plt.show()

# Find arbitrage opportunities
arbs = client.find_cross_arbitrage(league="nba", min_edge_pct=2.0)
print(f"Found {len(arbs)} arbitrage opportunities")
arbs.head(10)
```

---

## 5. Implementation Tasks

### Phase 1: Core Infrastructure (Week 1-2)

| Task | Description | Estimated Effort |
|------|-------------|------------------|
| **1.1** | Install OddsHarvester, verify CLI works | 1 hour |
| **1.2** | Create `OddsHarvesterClient` (CLI wrapper) | 4 hours |
| **1.3** | Create sports odds SQLAlchemy models | 2 hours |
| **1.4** | Create database connection utilities | 1 hour |
| **1.5** | Create `SportsOddsRepository` | 4 hours |
| **1.6** | Write unit tests for client + repo | 3 hours |

### Phase 2: Collection System (Week 2-3)

| Task | Description | Estimated Effort |
|------|-------------|------------------|
| **2.1** | Create `OddsHarvesterCollector` base class | 4 hours |
| **2.2** | Implement `backfill()` with parallel workers | 6 hours |
| **2.3** | Implement `collect_upcoming()` | 2 hours |
| **2.4** | Implement `collect_results()` | 2 hours |
| **2.5** | Add proxy rotation support | 2 hours |
| **2.6** | Extend `CollectionScheduler` for sports odds | 2 hours |
| **2.7** | Add CLI commands (`cuic-quant sports-collect`) | 2 hours |
| **2.8** | Write integration tests | 3 hours |

### Phase 3: Historical Backfill (Week 3-4)

| Task | Description | Estimated Effort |
|------|-------------|------------------|
| **3.1** | Configure proxy list | 1 hour |
| **3.2** | Run NBA 2021-2022 backfill | ~2 hours runtime |
| **3.3** | Run NBA 2022-2023 backfill | ~2 hours runtime |
| **3.4** | Run NBA 2023-2024 backfill | ~2 hours runtime |
| **3.5** | Run NBA 2024-2025 backfill | ~1 hour runtime |
| **3.6** | Verify data quality, fix gaps | 2 hours |

### Phase 4: Unified Interface (Week 4-5)

| Task | Description | Estimated Effort |
|------|-------------|------------------|
| **4.1** | Create `UnifiedOddsClient` class | 2 hours |
| **4.2** | Implement fuzzy market linking | 4 hours |
| **4.3** | Implement `get_linked_markets()` | 2 hours |
| **4.4** | Implement `find_cross_arbitrage()` | 3 hours |
| **4.5** | Implement `compare_closing_prices()` | 2 hours |
| **4.6** | Create example notebooks | 3 hours |
| **4.7** | Write documentation | 2 hours |

### Phase 5: Production Hardening (Week 5-6)

| Task | Description | Estimated Effort |
|------|-------------|------------------|
| **5.1** | Add comprehensive error handling | 2 hours |
| **5.2** | Add retry logic with exponential backoff | 2 hours |
| **5.3** | Add collection monitoring/alerting | 2 hours |
| **5.4** | Performance optimization (batch inserts) | 2 hours |
| **5.5** | Add data validation checks | 2 hours |
| **5.6** | Documentation and team onboarding | 2 hours |

---

## 6. Technical Decisions

### Decisions Made During Design

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Data source** | OddsHarvester (replace Odds API) | Free, unlimited scraping vs 500 req/month |
| **Integration approach** | CLI wrapper | Clean separation, no fork maintenance |
| **Interface design** | Fresh design (not drop-in) | Leverage OddsHarvester's strengths |
| **Primary use case** | Both arbitrage + backtesting | Full research capability |
| **Initial sport** | Basketball (NBA) | Start focused, expand later |
| **Markets** | All available | Maximum data coverage |
| **Database** | SQLite (PostgreSQL-ready) | Easy now, migrate later |
| **Parallelism** | 8 workers with proxy rotation | Balance speed vs blocking risk |
| **Historical range** | 2021-present | Match Polymarket's sports history |
| **Data scope** | Odds only (stats elsewhere) | OddsHarvester's strength |
| **Architecture** | Mirror Polymarket infrastructure | Consistency, familiar patterns |

### Data Volume Estimates

| Metric | Estimate |
|--------|----------|
| NBA seasons | 4 (2021-2025) |
| Total matches | ~5,200 |
| Bookmakers per match | ~30-40 |
| Odds rows | ~7-10 million |
| Database size | ~1-2 GB |
| Backfill time (8 parallel) | ~1-2 hours |

### Dependencies

**New Python packages:**
- None required (OddsHarvester is CLI-based)

**System dependencies:**
- `oddsharvester` CLI installed via `uv sync` or `pip install oddsharvester`
- Playwright browsers (installed by OddsHarvester)

**Optional:**
- Proxy service for parallel scraping

### Future Extensibility

**Adding a new sport:**
1. Insert row into `sports` table
2. Insert rows into `leagues` table
3. Run `collector.backfill(sport="new_sport", league="new_league", ...)`

No code changes required for supported OddsHarvester sports.

**PostgreSQL Migration:**
1. Create PostgreSQL database with two schemas: `polymarket`, `sports_odds`
2. Use `pgloader` or pandas to migrate SQLite data
3. Update connection strings in config
4. Both repositories work unchanged (SQLAlchemy abstraction)

---

## Appendix A: OddsHarvester CLI Reference

```bash
# Upcoming matches
oddsharvester upcoming \
  -s basketball \
  -l usa-nba \
  -m 1x2,over_under,spread,asian_handicap \
  -d 20250301 \
  --headless \
  --output json \
  --proxy http://proxy:8080

# Historical data
oddsharvester historic \
  -s basketball \
  -l usa-nba \
  --season 2024-2025 \
  -m 1x2,over_under,spread,asian_handicap \
  --headless \
  --output json \
  --proxy http://proxy:8080
```

---

## Appendix B: Example Queries

```python
# Get all NBA odds for January 2024
df = repo.get_odds_df(
    league="nba",
    start_date=date(2024, 1, 1),
    end_date=date(2024, 1, 31),
    markets=["1x2", "over_under"]
)

# Find best odds for a specific match
best = repo.get_best_odds_df(match_id="nba_20240115_lakers_celtics")

# Get odds movement (for line shopping analysis)
history = repo.get_odds_history_df(
    match_id="nba_20240115_lakers_celtics",
    market="spread"
)

# Cross-platform: Polymarket vs books
linked = client.get_linked_markets(league="nba", season="2023-2024")
arbs = client.find_cross_arbitrage(league="nba", min_edge_pct=2.0)
```

---

## Appendix C: Schema Migration (SQLite → PostgreSQL)

```sql
-- PostgreSQL setup
CREATE SCHEMA polymarket;
CREATE SCHEMA sports_odds;

-- Migrate using pgloader
-- pgloader sqlite:///data/polymarket.db postgresql:///cuic_quant?schema=polymarket
-- pgloader sqlite:///data/sports_odds.db postgresql:///cuic_quant?schema=sports_odds

-- Or via Python
import pandas as pd
from sqlalchemy import create_engine

sqlite_engine = create_engine("sqlite:///data/sports_odds.db")
pg_engine = create_engine("postgresql://user:pass@host/cuic_quant")

for table in ["sports", "leagues", "bookmakers", "matches", "odds_snapshots"]:
    df = pd.read_sql_table(table, sqlite_engine)
    df.to_sql(table, pg_engine, schema="sports_odds", if_exists="replace", index=False)
```

---

## week1-documentation-admin

# Week 1: Data Cleanliness Analysis

**Owner:** Vansheeka
**Deadline:** Thursday Feb 12
**Priority:** MEDIUM

---

## Your Role

Analyze the Railway database to understand what data we have, what's missing, and whether everything is clean and ready for modeling.

---

## Task 1: Database Inventory (Fri-Sat)

### What Data Exists?

Connect to Railway and document everything:

```python
# Connect to Railway
import pandas as pd
from sqlalchemy import create_engine
import os

engine = create_engine(os.environ['DATABASE_URL'])

# List all tables
tables_query = """
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
"""
tables = pd.read_sql(tables_query, engine)
print(tables)
```

For EACH table, document:
- Table name
- Row count
- Column names and types
- Date range of data
- Any obvious gaps

### Create Inventory Document

Create `docs/reference/data-inventory.md`:

```markdown
# Data Inventory - Railway Database

Last updated: [DATE]

## Tables Overview

| Table | Rows | Date Range | Status |
|-------|------|------------|--------|
| price_snapshots | 90,000+ | Jan-Feb 2026 | ✓ Complete |
| sportsbook_matches | 0 | - | ⏳ Pending (Alfie) |
| ... | ... | ... | ... |

## Table Details

### price_snapshots
- **Rows:** X
- **Columns:** [list]
- **Date range:** X to Y
- **Missing data:** [any gaps?]

### sportsbook_matches
- **Status:** Empty - waiting for Alfie's CSV
- **Expected:** Wed Feb 12
```

---

## Task 2: Data Quality Analysis (Sat-Wed)

### Analyze Existing Data

Focus on `price_snapshots` (the Polymarket data). Check:

**1. Completeness**
- Any NULL values? Which columns?
- Any events with missing snapshots?
- Time gaps between snapshots?

**2. Correctness**
- Probabilities between 0 and 1?
- Timestamps make sense?
- Event names consistent?

**3. Consistency**
- Same event spelled differently?
- Duplicate rows?
- Timezone issues?

### Create Analysis Notebook

Create `research/notebooks/analysis/data_quality.ipynb`:

```python
# Cell 1: Overview
"""
# Data Quality Analysis

Checking cleanliness of Railway database for modeling readiness.
"""

# Cell 2: Connect and count
import pandas as pd
from sqlalchemy import create_engine
import matplotlib.pyplot as plt

engine = create_engine(os.environ['DATABASE_URL'])

# Get row counts for all tables
# ...

# Cell 3: NULL analysis
"""
## Missing Values
"""
df = pd.read_sql("SELECT * FROM price_snapshots LIMIT 10000", engine)
print("NULL counts:")
print(df.isnull().sum())

# Cell 4: Value ranges
"""
## Value Ranges
"""
# Check probabilities are 0-1
# Check timestamps are reasonable
# ...

# Cell 5: Duplicates
"""
## Duplicate Check
"""
# Check for duplicate rows
# ...

# Cell 6: Visualizations
"""
## Data Coverage
"""
# Plot: snapshots over time (are there gaps?)
# Plot: events by count
# Plot: NULL distribution
```

### Visualizations to Include

1. **Timeline chart** - When do we have data? Any gaps?
2. **Completeness heatmap** - Which columns have NULLs?
3. **Distribution plots** - Are values in expected ranges?

---

## Task 3: Status Tracking (Ongoing)

Keep `team/PROJECT_STATUS.md` updated:

```markdown
# Project Status - Week 1

## Data Status

| Dataset | Rows | Quality | Owner | Notes |
|---------|------|---------|-------|-------|
| price_snapshots | 90K | ✓ Clean | - | Ready |
| sportsbook_matches | 0 | ⏳ | Alfie | Mon |
| sportsbook_odds | 0 | ⏳ | Alfie | Mon |

## Infrastructure Status

| Component | Owner | Status |
|-----------|-------|--------|
| DB schemas | Dietrich | ⏳ |
| Backtester | James | ⏳ |
| ... | ... | ... |
```

---

## Who You Work With

| Person | Interaction | When |
|--------|-------------|------|
| Dietrich | Ask about table schemas | Fri |
| Max | Coordinate on validation | Mon |
| Everyone | Collect status updates | Daily |

---

## Resources

**Required Reading:**
- `docs/SOPs/file-structure.md`
- `docs/SOPs/modularity-upgrades.md`
- `docs/SOPs/team-sops.md`

**For Analysis:**
- pandas: https://pandas.pydata.org/docs/
- matplotlib: https://matplotlib.org/stable/gallery/

**Claude Code Prompts:**
- "Analyze DataFrame for NULL values and data quality"
- "Create data completeness visualization"
- "Check for duplicates and inconsistencies in pandas"

---

## Done Checklist

- [ ] Connected to Railway, listed all tables
- [ ] Data inventory document created
- [ ] Quality analysis notebook with findings
- [ ] At least 3 visualizations
- [ ] PROJECT_STATUS.md updated
- [ ] Reported any data issues found

---

## Thursday Presentation (2 min)

1. Show data inventory (what we have vs missing)
2. Show 1-2 quality visualizations
3. Report any issues found (NULLs, gaps, etc.)

---

