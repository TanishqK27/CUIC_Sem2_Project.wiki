# Team Overview

## 1-Month Plan

# CUIC Quant: 1-Month Sprint Plan

**Start Date:** February 5, 2026
**End Date:** March 5, 2026
**Goal:** Presentation-ready notebook with full pipeline: Data → Strategy → Backtest → Results

---

## Critical Rules

> ⚠️ **Infrastructure before research. No exceptions.**
>
> We've had issues with people wanting to skip to the "fun" model/research work before the data pipelines are built. This doesn't work. If your data pipeline is broken, your model is worthless.
>
> **You cannot work on models/research until your infrastructure task is complete and validated.**

> 📋 **Weekly accountability requirements:**
>
> 1. **Update your LOG.md** — Every week before Thursday meeting
> 2. **Update your TASKS.md** — Mark progress, blockers, completed items
> 3. **Prepare 5-min presentation** — Each team presents progress at Thursday meeting
>
> No updates = no voice in the meeting.

---

## Deliverable Standards

Every deliverable must meet these criteria before it's considered "done":

| Requirement | Description |
|-------------|-------------|
| **Working code** | Runs without errors, handles edge cases |
| **Documentation** | Clear docstrings, README or markdown explanation |
| **Example notebook** | Jupyter notebook showing how to use it |
| **Validated** | Tested with real data, reviewed by at least one other person |

**If it doesn't have documentation and an example notebook, it's not finished.**

---

## Team Assignments

| Workstream | Members | Lead |
|------------|---------|------|
| **Data Team** | Alfie, Max, Miran | Dietrich (advisor) |
| **Backtester Team** | James, Ben, Vansheeka | James |
| **Models Team** | Mya, Ismaeel | Mya |
| **Oversight/Support** | Tan, Andrii, Dietrich | Tan |

**Notes:**
- Weaker members paired with stronger ones
- Dietrich advises Data Team (owns Railway DB)
- Tan and Andrii float between teams to unblock issues
- Each team lead is responsible for their team's Thursday presentation

---

## Weekly Schedule

| Week | Dates | Thursday Meeting | Primary Focus |
|------|-------|------------------|---------------|
| **1** | Feb 5-11 | Feb 12 | Data infrastructure |
| **2** | Feb 12-18 | Feb 19 | EDA + Backtester skeleton |
| **3** | Feb 19-25 | Feb 26 | Models implemented |
| **4** | Feb 26-Mar 4 | **Mar 5 (Final)** | Integration + presentation-ready notebook |

---

## Thursday Meeting Format

| Segment | Description |
|---------|-------------|
| Data Team | Demo deliverables, show working queries/data |
| Backtester Team | Demo deliverables, show notebook running |
| Models Team | Demo deliverables, show predictions/results |
| Next week assignments | Assign specific tasks for next week |

**Rules:**
- Thursdays are for **demos and deliverables**, not questions and problem-solving
- Come prepared — no "I didn't have time"
- Demo working code, not slides

---

## Parallel Workstreams

Three teams work in parallel, converging in Week 4:

```
DATA TEAM              BACKTESTER TEAM         MODELS TEAM
    │                        │                       │
    ▼                        ▼                       ▼
Week 1: Build            Week 1: Design          Week 1: Research only
Week 2: Validate         Week 2: Build           Week 2: Prototype
Week 3: Support          Week 3: Integrate       Week 3: Build
Week 4: ──────────────── ALL CONVERGE ────────────────────
```

---

## Week 1: Data Infrastructure (Feb 5-11)

**Objective:** All data sources flowing into Railway PostgreSQL database.

### Data Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| OddsHarvester pipeline | Alfie, Max | Historical NBA odds in Railway DB, documented schema, example query notebook |
| NBA Stats pipeline | Miran | Player/team stats in Railway DB via `nba_api`, documented schema, example query notebook |
| Data validation report | Team | Markdown doc confirming row counts, date ranges, data quality |

### Backtester Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Backtester design doc | James | Markdown spec: interfaces, data flow, strategy format |
| Framework research | Ben, Vansheeka | Summary of `sports-betting` library and patterns we'll use |

### Models Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Literature review | Mya | Markdown doc: Markov chains, XGBoost for sports betting, with paper links |
| Feature wishlist | Ismaeel | List of features models will need (price gaps, NBA stats, etc.) |

### Thursday Meeting (Feb 12)
- [ ] Data Team: Demo query showing OddsHarvester + NBA data in Railway DB
- [ ] Backtester Team: Present design document
- [ ] Models Team: Present research notes and feature wishlist

---

## Week 2: EDA + Backtester Skeleton (Feb 12-18)

**Objective:** Understand the data, have a working backtester notebook.

### Data Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| EDA notebook | Alfie, Max | Notebook analyzing Polymarket vs Sportsbook gaps, visualizations, insights |
| Feature engineering | Miran | Derived columns added to DB (gap %, rolling averages, etc.), documented |

### Backtester Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Backtester notebook v1 | James, Ben | Core loop working: iterate dates, apply strategy, track P&L |
| Metrics module | Vansheeka | Functions for win rate, ROI, Sharpe ratio, max drawdown |
| Dummy strategy test | Team | Backtester validated with simple "always bet home" strategy |

### Models Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Baseline model | Mya | Logistic regression on Polymarket data, notebook with results |
| Model interface spec | Ismaeel | Document defining Input → Output format for all models |

### Thursday Meeting (Feb 19)
- [ ] Data Team: Demo EDA notebook with key insights
- [ ] Backtester Team: Demo backtester running dummy strategy
- [ ] Models Team: Demo baseline model producing predictions

---

## Week 3: Models Implemented (Feb 19-25)

**Objective:** Multiple models producing signals, integrated with backtester.

### Data Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Query optimization | Team | Common queries documented and optimized |
| Additional data | As needed | Fill any gaps other teams identify |

### Backtester Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Strategy integration | James | Models plugged into backtester, producing results |
| Comparison framework | Ben | Run multiple strategies side-by-side |
| Visualization | Vansheeka | P&L curves, drawdown charts, comparison tables |

### Models Team Deliverables

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Markov Chain model | Mya | State transition model on price gaps, notebook with backtest results |
| XGBoost model | Mya, Ismaeel | ML model using combined features, notebook with backtest results |

### Thursday Meeting (Feb 26)
- [ ] Data Team: Confirm all data needs are met
- [ ] Backtester Team: Demo comparing multiple strategies
- [ ] Models Team: Demo each model's performance metrics

---

## Week 4: Integration + Polish (Feb 26-Mar 4)

**Objective:** Single presentation-ready notebook demonstrating the full pipeline.

### All Teams Converge

| Deliverable | Owner | Definition of Done |
|-------------|-------|-------------------|
| Master notebook | All | One notebook running complete workflow |
| Clean visualizations | Backtester Team | Charts suitable for presentation |
| Documentation | All | Clear markdown cells explaining each step |
| Error handling | All | Graceful handling of missing data, edge cases |
| Performance summary | Models Team | Which strategy won? By how much? |

### Master Notebook Structure

```
1. Introduction & Setup
   - What this notebook does
   - Required dependencies

2. Load Data
   - Connect to Railway DB
   - Pull Polymarket, Sportsbook, NBA Stats

3. Feature Engineering
   - Create derived features
   - Prepare model inputs

4. Select Strategy
   - Parameter: choose Markov, XGBoost, or rules-based
   - Parameter: date range, bet sizing

5. Run Backtest
   - Execute strategy over historical data
   - Track all trades and P&L

6. Results & Visualization
   - P&L curve
   - Key metrics (Sharpe, ROI, win rate)
   - Comparison charts

7. Conclusions
   - What worked
   - Recommendations
   - Next steps
```

### Final Meeting (Mar 5)
- [ ] Full demo of master notebook
- [ ] Present findings and strategy recommendations
- [ ] Discuss next iteration improvements

---

## End State

A Jupyter notebook where you can:
1. Select a strategy (Markov, XGBoost, simple rules-based)
2. Set date range and parameters
3. Run cells
4. See visualized P&L, metrics, and comparison charts

**Presentation-ready for stakeholders.**

---

## Individual Accountability

### Weekly Requirements (Every Week)

| Task | Where | Deadline |
|------|-------|----------|
| Update your LOG.md | `team/<your-name>/LOG.md` | Wednesday night |
| Update your TASKS.md | `team/<your-name>/TASKS.md` | Wednesday night |
| Prepare team demo | Working code/notebook | Thursday meeting |

### When You're Stuck

**Do NOT wait for Thursday meetings to ask questions.** Try these first, in order:

1. **Google / Stack Overflow / ChatGPT** — Most technical issues are solved
2. **Ask your team lead** — They should know or can point you to someone
3. **Ask in team chat** — Someone else may have hit the same issue
4. **Ask Andrii or Dietrich** — For architecture/data questions
5. **Ask Tan** — Only after exhausting the above

If you're blocked for more than a day without asking for help, that's on you.

---

## Resources

### Data Collection
- [OddsHarvester](https://github.com/jordantete/OddsHarvester) — Sports odds scraper
- [nba_api](https://github.com/swar/nba_api) — NBA.com stats API

### Backtesting
- [sports-betting](https://github.com/georgedouzas/sports-betting) — Backtesting framework reference

### Models
- [NBA-ML-Sports-Betting](https://github.com/kyleskom/NBA-Machine-Learning-Sports-Betting) — XGBoost reference
- [NFL Markov Predictor](https://github.com/flancast90/NFL_Markov_Predictor) — Markov chain reference

### Existing Infrastructure
- Database Guide: `docs/reference/database-guide.md`
- Connection Guide: `docs/guides/connecting-to-database.md`
- Data Exploration: `tools/polymarket_data_exploration.ipynb`

---

## Questions?

See "When You're Stuck" above. Exhaust all other options before escalating to Tan.

---

## Current Week

# Week 1 Sprint: Feb 6-12, 2026

**Deadline:** Thursday Feb 12 (Presentation Day)
**Coordinator:** Miran (updates Daily Status tables below)

---

## Who Delivers What to Whom

```mermaid
flowchart TD
    subgraph Data
        Max -->|NBA stats| Dietrich
        Alfie -->|Odds data| Dietrich
    end

    subgraph Tools
        Mya -->|Test data| James
        James -->|Backtester| Ismaeel
        Ben -->|Metrics| Ismaeel
    end

    subgraph Research
        Dietrich -->|Database| Mya
        Mya --> Analysis[Sportsbook Analysis]
        Dietrich --> Polymarket[Polymarket Analysis]
        Miran --> Papers[Paper Summaries]
    end

    subgraph Support
        Vansheeka --> Inventory[Data Inventory]
        Ismaeel --> Notes[Meeting Notes]
        Miran --> Updates[Daily Updates]
    end
```

**Key Deadlines:**

- **Friday:** Mya sends test data to James
- **Sunday:** Max and Alfie send data to Dietrich
- **Tuesday:** James and Ben send code to Ismaeel for testing

---

## Timeline (Gantt)

```mermaid
gantt
    title Week 1 Sprint (Fri 6 → Thu 12)
    dateFormat  YYYY-MM-DD
    axisFormat  %a %d

    section Data Team
    Max - Collect NBA stats          :max1, 2026-02-06, 2d
    Max - Validate and send          :max2, 2026-02-08, 1d
    Alfie - Setup scraper            :alf1, 2026-02-06, 1d
    Alfie - Scrape odds              :alf2, 2026-02-07, 2d
    Alfie - Validate and send        :alf3, 2026-02-09, 1d

    section Database Team
    Dietrich - Create tables         :diet1, 2026-02-06, 2d
    Dietrich - Load all data         :diet2, 2026-02-09, 1d
    Dietrich - Verify joins          :diet3, 2026-02-10, 1d
    Dietrich - Data analysis         :diet4, 2026-02-11, 1d

    section Tools Team
    Mya - Test data for James        :crit, mya1, 2026-02-06, 1d
    James - Build backtester         :jam1, 2026-02-06, 4d
    James - Write documentation      :jam2, 2026-02-10, 1d
    Ben - Build metrics module       :ben1, 2026-02-06, 4d
    Ben - Write documentation        :ben2, 2026-02-10, 1d
    Ismaeel - Test both modules      :isa1, 2026-02-10, 2d

    section Research Team
    Mya - Sportsbook analysis        :mya2, 2026-02-09, 3d
    Miran - Find research papers     :mir1, 2026-02-06, 4d
    Miran - Write paper summaries    :mir2, 2026-02-10, 2d
    Vansheeka - Data inventory       :van1, 2026-02-08, 4d

    section Coordination
    Miran - Daily check-ins          :mir3, 2026-02-06, 5d
    Ismaeel - Thursday meeting notes :isa2, 2026-02-12, 1d

    section Milestones
    Test data to James               :milestone, m1, 2026-02-06, 0d
    All data to Dietrich             :milestone, m2, 2026-02-09, 0d
    Database ready                   :milestone, m3, 2026-02-10, 0d
    Presentation day                 :milestone, m4, 2026-02-12, 0d
```

---

## Handoff Schedule

| Day | Who | Delivers | To | Format |
|-----|-----|----------|-----|--------|
| **Fri 6** | Mya | `test_games.csv` | James | CSV with 20+ rows |
| **Sun 8** | Max | 3 NBA CSVs | Dietrich | `team_stats`, `player_stats`, `game_logs` |
| **Sun 8** | Alfie | 2 Odds CSVs | Dietrich | `matches`, `odds` |
| **Mon 9** | Dietrich | Database ready | Team | Railway PostgreSQL |
| **Tue 10** | James | Backtester | Ismaeel | Python module |
| **Tue 10** | Ben | Metrics | Ismaeel | Python module |
| **Wed 11** | Ismaeel | Bug reports | James/Ben | Markdown |
| **Thu 12** | All | Presentation | Tan | Ready |

---

## Stream Details

### Stream 1: Data Collection → Database

```mermaid
flowchart TB
    subgraph Friday-Saturday
        M1[Max: nba_api setup]
        A1[Alfie: Fork OddsHarvester]
    end

    subgraph Saturday-Sunday
        M2[Max: Collect 4 seasons]
        A2[Alfie: Scrape 2+ weeks odds]
    end

    subgraph Sunday
        M3[Max: Validate CSVs]
        A3[Alfie: Validate CSVs]
        D1[Dietrich: Tables ready]
    end

    subgraph Monday
        D2[Dietrich: Load all CSVs]
        D3[Dietrich: Verify joins work]
    end

    M1 --> M2 --> M3
    A1 --> A2 --> A3
    M3 -->|"3 CSVs"| D2
    A3 -->|"2 CSVs"| D2
    D1 --> D2 --> D3
```

**Key Join Column:** `team_abbr` (3-letter codes: LAL, BOS, MIA, etc.)

---

### Stream 2: Analysis Tools → Testing

```mermaid
flowchart TB
    subgraph "Friday (CRITICAL)"
        MYA[Mya: test_games.csv]
    end

    subgraph Friday-Sunday
        JAM1[James: Backtester with dummy data]
        BEN1[Ben: Metrics module]
    end

    subgraph Monday-Tuesday
        JAM2[James: Integrate real test data]
        BEN2[Ben: Add integration tests]
    end

    subgraph Tuesday-Wednesday
        ISA1[Ismaeel: Test backtester]
        ISA2[Ismaeel: Test metrics]
    end

    subgraph Wednesday
        BUGS[Bug reports to James/Ben]
    end

    MYA -->|"FRIDAY!"| JAM1
    JAM1 --> JAM2
    BEN1 --> BEN2
    JAM2 --> ISA1
    BEN2 --> ISA2
    ISA1 --> BUGS
    ISA2 --> BUGS
```

**Critical Path:** Mya's test data blocks James. Must deliver Friday.

---

### Stream 3: Research & EDA

```mermaid
flowchart TB
    subgraph "Parallel Research"
        MIR1[Miran: Find 3-5 papers]
        MIR2[Miran: Daily check-ins]
    end

    subgraph "After Database Ready"
        D_EDA[Dietrich: Polymarket EDA]
        M_EDA[Mya: Sportsbook EDA]
    end

    subgraph "Documentation"
        VAN[Vansheeka: Data inventory]
        ISA[Ismaeel: Meeting notes]
    end

    MIR1 --> MIR3[Paper summaries]
    D_EDA --> INSIGHTS[Research findings]
    M_EDA --> INSIGHTS
```

---

## Status Key

| Symbol | Meaning |
|--------|---------|
| :white_check_mark: | Completed |
| :hourglass_flowing_sand: | In Progress |
| :x: | Blocked |
| :warning: | At Risk |

---

## Daily Status (Miran updates)

### Friday Feb 6

| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | Linux compatibility errors observed but have been resolved |
| Alfie | ⏳ | Starting Saturday |
| Dietrich | ⏳ | Waiting for data|
| James | ⏳ | Haven't started due to illness|
| Ben | ✅ | Finished task with dummy data, waiting on James for real data |
| Mya | ✅ | Test Data Generator completed |
| Ismaeel | ✅ | Completed set up on VS. Created dummy back tester input and output |
| Vansheeka | ⏳ | Still setting up environment |

### Saturday Feb 7

| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | Booting up data collection |
| Alfie | ✅ | Worked on 2010s data, on track for others |
| Dietrich | ⏳ | Still waiting |
| James | ⏳ | Still ill |
| Ben | ✅ | Path issues |
| Mya | ✅ | Waiting for Alfie |
| Ismaeel | ✅ | Everything going smoothly |
| Vansheeka | ⚠️ | No updates provided |

### Sunday Feb 8

| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | Still booting up data collection |
| Alfie | ✅ | Handed over to Diestrich |
| Dietrich | ✅ | Looking at code and putting it into DB |
| James | ⏳ | Still ill |
| Ben | ✅ | Updated log |
| Mya | ✅ | Still waiting for Alfie |
| Ismaeel | ✅ | Progress remains unchanged |
| Vansheeka | ⚠️ | Still setting up the environment |

### Monday Feb 9

| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | Still booting up data collection |
| Alfie | ✅ | Progress remians unchanged |
| Dietrich |  |  |
| James | ⏳ | Still ill |
| Ben | ✅ | Progress remains unchanged|
| Mya | ✅ | Got data off Alfie and made a start on notebook |
| Ismaeel | ✅ | Waiting to test James and Ben's code |
| Vansheeka | ⚠️ | No updates provided |

### Tuesday Feb 10

| Person | Status | Notes |
|--------|--------|-------|
| Max | ✅ | Final modification to csvs, making it granular as possible |
| Alfie | ✅ | Updated work |
| Dietrich |  |  |
| James | ⏳ | Still ill |
| Ben |  |  |
| Mya | ✅ | Uploaded work to Git Hub |
| Ismaeel | ✅ | Progress remains unchanged |
| Vansheeka | ⏳ | Working through some problems with committing the data inventory, and started understanding how to analyse the data and what to look for |

### Wednesday Feb 11

| Person | Status | Notes |
|--------|--------|-------|
| Max |  |  |
| Alfie | ✅ | Progress remains unchanged |
| Dietrich |  |  |
| James | ⏳ | Helped Ben |
| Ben | ✅ | Completed task |
| Mya |  |  |
| Ismaeel | ✅ | Tested James' code |
| Vansheeka |  |  |

### Friday Feb 13

| Person | Status | Notes |
|--------|--------|-------|
| Max |  | No updates provided |
| Alfie | ⏳ | Haven't started |
| Dietrich | ✅ | Uploaded tabs data to database |
| James |  | No updates provided |
| Ben | ⏳ | Haven't started |
| Mya | ⏳ | Haven't started |
| Ismaeel | ⏳ | Haven't started |
| Vansheeka |  |  |
| Andrii | ⏳ | Haven't started |

### Saturday Feb 14

| Person | Status | Notes |
|--------|--------|-------|
| Max |  | No updates provided |
| Alfie | ⏳ | Haven't started |
| Dietrich |  | No updates provided |
| James |  | No updates provided |
| Ben | ⏳ | Haven't started |
| Mya | ⏳ | Haven't started |
| Ismaeel | ⏳ | Meeting notes summary |
| Vansheeka |  |  |
| Andrii | ✅ | Set up environment, managed to connect to Diestrich's database |

### Sunday Feb 15

| Person | Status | Notes |
|--------|--------|-------|
| Max |  | No updates provided  |
| Alfie | ⏳ | Haven't started |
| Dietrich |  | No updates provided  |
| James |  | No updates provided  |
| Ben |  | No updates provided  |
| Mya | ⏳ | Haven't started |
| Ismaeel | ✅ | Uploaded meeting notes |
| Vansheeka |  |  |
| Andrii | ✅ | Cleaning data |

### Monday Feb 16

| Person | Status | Notes |
|--------|--------|-------|
| Max |  |  |
| Alfie |  |  |
| Dietrich |  |  |
| James |  |  |
| Ben |  |  |
| Mya |  |  |
| Ismaeel |  |  |
| Vansheeka |  |  |
| Andrii |  |  |
---

## Escalation Path

**Blocked?** Tell Miran immediately → Miran escalates to Tan if critical.

**Missing handoff?** Don't wait. Use dummy data (see task briefs for formats).
