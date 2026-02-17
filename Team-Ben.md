# Team - Uben

## Log

# Ben's Work Log

Personal work log for the CUIC Quant Fund project. Entries are in reverse chronological order.

---

## How to Update

Use the `/update-log` skill:
```
/update-log ben <description of work>
```

---

## Log Entries

### 2026-02-12

- metrics module built and working with James's backtester

### 2026-02-08

- completed dummy test data notebook and init file, awaiting backtester output from james to build metrics module

### 2025-02-01

- Joined CUIC Quant Fund project

---

<!-- New entries will be added above this line -->


---

## Tasks

# Ben's Tasks

## Week 1: Metrics Module (Feb 6-12)

### To Do
- [ ] Create dummy backtester output CSV for testing
- [ ] Implement `calculate_sharpe_ratio()`
- [ ] Implement `calculate_max_drawdown()`
- [ ] Implement `calculate_win_rate()`
- [ ] Implement `calculate_profit_factor()`
- [ ] Implement `calculate_all_metrics()` wrapper
- [ ] Handle edge cases (empty data, all wins, all losses)
- [ ] Create test notebook at `tools/test_metrics.ipynb`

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
- Module location: `src/cuic_quant/metrics/__init__.py`
- Don't wait for James — use dummy data
- See `team/ben/work/task_briefs/week1-metrics-module.md` for full spec
