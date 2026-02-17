# Team - Ualfie

## Log

# Alfie's Work Log

Personal work log for the CUIC Quant Fund project. Entries are in reverse chronological order.

---

## How to Update

Use the `/update-log` skill:
```
/update-log alfie <description of work>
```

---

## Log Entries

### 2026-02-08

- Handed the data over to Dietrich using google drive and complete task for the week

### 2026-02-07

- Done dummy work and now working on setting up OddsHarvester

### 2025-02-01

- Joined CUIC Quant Fund project

---

<!-- New entries will be added above this line -->

---

## Tasks

# Alfie's Tasks

## Week 1: Odds Collection + Validation (Feb 6-12)

### To Do
- [ ] Fork OddsHarvester repo and test locally
- [ ] Create `scripts/scrape_nba_odds.py` wrapper script
- [ ] Scrape NBA odds data (at least 2 weeks of games)
- [ ] Generate `data/raw/sportsbook_matches.csv`
- [ ] Generate `data/raw/sportsbook_odds.csv`
- [ ] Run `validate_matches_csv()` - pass all checks
- [ ] Run `validate_odds_csv()` - pass all checks
- [ ] Send validated CSVs to Dietrich for database loading
- [ ] Update `team/alfie/LOG.md` daily

### In Progress
| Task | Started | Notes |
|------|---------|-------|
| | | |

### Completed
| Task | Completed | Notes |
|------|-----------|-------|
| | | |

---

## Notes
- CSVs use `team_abbr` (3-letter codes: LAL, BOS, etc.) for database joins
- external_id format: `nba_{YYYYMMDD}_{away}_{home}`
- See `team/alfie/work/task_briefs/week1-odds-collection.md` for full spec
