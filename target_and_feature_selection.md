# Target and Feature Selection: From Data Findings to the Prediction Task

**Dataset:** outage records of the Shariati sub-transmission area (North-East Tehran),
1395/01 – 1404/06 (2016-03 – 2025-09): **2,764 outage events** (1,930 unplanned, 834 planned).

This document summarises what data cleaning (Notebook 00), date conversion (Notebook 01) and EDA (Notebook 02)
showed, and how each finding leads to a decision about **what to predict** and **which inputs to use**.

---

## 1. Network hierarchy

Electricity flows from top to bottom. Numbers are from this dataset.

| Level | Network element | Column in data | In this dataset |
|---|---|---|---|
| ① | **Sub-transmission substation** (پست فوق توزیع): steps down to medium voltage | dropped (constant) | **1** substation: Shariati (code 257) |
| ② | **MV feeder** (فیدر فشار متوسط): medium-voltage cable leaving the substation | `GISCODE فیدر فشار متوسط` | **4** feeders |
| ③ | **Distribution substation** (پست توزیع): transformer from MV to LV | `GISCODE پست توزیع`, `نوع پست` | **79** substations |
| ④ | **LV feeder / circuit** (فیدر فشار ضعیف): LV cable leaving the substation, protected by a feeder-switch fuse | `فیدر فشار ضعیف` | circuit numbers 1–15 and 21 |
| ⑤ | **Branch boxes and fuses** (جعبه انشعاب، شالتر): street boxes splitting the cable to buildings | described in `جداکننده`, `اشکال` | e.g. جعبه 25×3, شالتر 250 |
| ⑥ | **Customer** (مشترک): meter and meter fuse (کنتور) | described in `اشکال` | – |

| MV feeder | Distribution substations | Outages | Outages per substation |
|---|---|---|---|
| 112240 Zomorrod | 24 | 953 | 39.7 |
| 112260 Hosseinieh Ershad | 17 | 624 | 36.7 |
| 112280 Shahrzad | 17 | 637 | 37.5 |
| 112320 Bayat | 21 | 550 | 26.2 |
| **Total** | **79** | **2,764** | |

| Voltage level (`سطح ولتاژ`) | Network levels | Outages | Unplanned |
|---|---|---|---|
| Upstream (فوق توزیع) | ① and above | 16 | 0 |
| MV (فشار متوسط) | ② and MV side of ③ | 339 | 129 |
| LV (فشار ضعیف) | LV side of ③, ④, ⑤, ⑥ | 2,402 | **1,798 (93%)** |
| Generation (تولید) | above ① | 7 | 3 |

---

## 2. From findings to decisions

| # | Finding | Evidence | Decision |
|---|---|---|---|
| F1 | **Unplanned outages are faults; planned outages are the utility's own decisions.** | Planned work is steady through the year (≈ 1.3× more in spring/summer); unplanned outages ≈ 2.8× more. | **Target = unplanned outages only.** |
| F2 | **Faults happen on the LV network.** | 93% of unplanned outages are LV; fuses are 60% of known fault types. | Faults are assigned to the **distribution substation** that supplies the LV network. |
| F3 | **Faults concentrate and repeat at the same substations.** | 10 of 79 substations (13%) hold 50% of all outages; median 14 outages per substation, max 192. | **Unit = distribution substation.** Each substation's **own fault history** is the main input. |
| F4 | **Strong seasonal pattern.** | Tir–Mordad (≈ late June – late August) hold ≈ half of all unplanned outages; sharp drop in Shahrivar. | **Jalali month** as a calendar input. |
| F5 | **Summer faults are load-related.** | Overload 66%, overload or imbalance 73%, inadequate protection 75% in summer (baseline 56%); water ingress only 8%. | **Last fault reason** as an optional input. |
| F6 | **Fault rate differs by substation type and size.** | Ground-mounted 54.3 and underground 36.9 outages per substation vs kiosk 13.8, pole-mounted 8.0. | **Substation type** and a **size proxy** as static inputs. |
| F7 | **Faults at one substation are rare on a single day.** | Median substation: 14 outages in 9.5 years. | **Weekly** rows instead of daily (a daily target would be almost all zeros). |
| F8 | **The recording system changed around 1399-2 (autumn 2020).** | Three columns change at the same time: recorded by (one person → many users), zone (not recorded → recorded), reporter (always "customer" → several channels). Unplanned counts are higher afterwards. | Use data **from 1399-2 onwards** (or add a before/after indicator). |
| F9 | **Event details are known only after an outage.** | Fault type, reason, duration, load, device rating are filled in after the event. | They may be used **only as history from past weeks**, never for the week being predicted (no leakage). |
| F10 | **Some events have no substation.** | 106 events (3.8%), mostly MV (81), upstream (16), generation (5). | These events are **excluded** (they cannot be assigned to a substation). |

---

## 3. The prediction task

> **For every distribution substation, each week: predict the probability that at least one unplanned fault
> will happen at that substation in the next 7 days.**

| Element | Definition |
|---|---|
| **Row** | one distribution substation × one week |
| **Target** | 1 = at least one unplanned fault at the substation during the week; 0 = none |
| **Inputs** | information available **before** the week starts |
| **Period** | from 1399-2 onwards (≈ 5 years) |
| **Rough size** | 79 substations × ≈ 250 weeks ≈ 20,000 rows; ≈ 5–7% positive (to be confirmed) |
| **Split** | by time (train → validation → test), never random |

**Example row** (substation `E914@…C974`, week starting 1402/04/10):

| Input | Value |
|---|---|
| Faults in the last 1 / 4 / 12 weeks | 1 / 3 / 5 |
| Weeks since the last fault | 1 |
| Reason of the last fault | overload |
| Jalali month | Tir |
| Substation type | ground-mounted |
| MV feeder | 112240 |
| Size proxy (average faults per year, training period) | 22 |
| **Target: fault this week?** | **1** |

---

## 4. Column decisions

### 4.1 Columns used

| Role | Column | Meaning | Reason |
|---|---|---|---|
| **Key** | `GISCODE پست توزیع` | distribution substation | unit of prediction (F3) |
| **Key** | `date` | Gregorian date | assigns each event to its week |
| **Target** | `نوع قطعی` | planned / unplanned | only unplanned outages count as faults (F1) |
| **Filter** | `گروه قطع` | outage group | excludes upstream and generation shortage (not local faults) |
| **Filter** | `سطح ولتاژ` | voltage level | identifies events above the substation, which have no substation (F10) |
| **Filter / split** | `jalali_year` | Jalali year | keeps data from 1399-2 onwards (F8); time-based split |
| **Calendar input** | `jalali_month` | Jalali month | strongest seasonal signal (F4) |
| **Static input** | `نوع پست` | substation type | fault rate differs by type (F6) |
| **Static input** | `GISCODE فیدر فشار متوسط` | MV feeder | which feeder supplies the substation |
| **Static input** | `منطقه اصلی` | region | location (to check: constant per substation) |

### 4.2 Inputs built from the event history (new columns)

| Input | How it is built | Reason |
|---|---|---|
| Faults in the last 1 / 4 / 12 weeks | count of past unplanned faults at the substation | faults repeat at the same places (F3) |
| Weeks since the last fault | gap to the most recent fault | recent faults may signal an unresolved cause |
| Size proxy | average faults per year, **training period only** | larger substations have more faults (F6); training-only avoids leakage |
| Last fault reason *(optional)* | `علت اشکال` of the most recent fault; "unknown" if missing | load-related reasons are summer-linked (F5); 48% missing |

### 4.3 Optional (later versions)

| Column | Possible use |
|---|---|
| `علت قطع` (outage reason) | cleaner target: remove theft and customer-meter faults ("network faults only") |
| `مدت زمان خاموشی به دقیقه`, `تکی یا کلی` | history inputs, e.g. average duration of past faults |

### 4.4 Columns not used

| Group | Columns | Reason |
|---|---|---|
| Identifiers | `ردیف یکتا`, `source_file` | identify or trace events; no predictive meaning |
| Finer location | `فیدر فشار ضعیف`, `آدرس` | finer than the unit; 29% missing / free text |
| Outage details | `اشکال`, `شرح حادثه`, `جداکننده` | known only after the event; fault type 44% missing; free text |
| Impact | `بار قطع شده (MW)`, `انرژی توزیع نشده (KWH)`, `جریان قطع اولیه` | describe outage size, not whether a fault happens |
| Recording | `گزارش دهنده`, `کاربر ثبت کننده` | recording artefacts (F8); staff names |
| Duplicate time information | `jalali_day`, `outage_start`, `outage_end`, `year`, `month`, `season` | contained in `date` / `jalali_month` |
| Finer than a week | `weekday_iran`, `weekday_name`, `hour` | weekly rows cover all weekdays and hours |

---

## 5. Planned ablation study

**Goal:** measure how much each group of inputs adds, starting from the simplest model.
Inputs are added **one group at a time**, with the same model, data split and metrics at every step.

| Step | Model inputs | Question |
|---|---|---|
| **M0** | none: each substation's historical fault rate (no model) | How good is a simple rate? |
| **M1** | **history only**: faults in last 1/4/12 weeks, weeks since last fault | Does a substation's own recent history predict its next fault? |
| **M2** | M1 + **calendar** (Jalali month) | Does the season add information beyond recent history? |
| **M3** | M2 + **static substation info** (type, feeder, region, size proxy) | Do substation characteristics help? |
| **M4** | M3 + **last fault reason** | Does the *type* of past fault (e.g. overload) help? |

**Metrics** (the target is imbalanced, so accuracy is not used):
- **PR-AUC**: how well faults are ranked above non-faults
- **Brier score**: how accurate the probabilities are
- **Faults caught in the top 10%**: share of next week's faults found by inspecting the 10% riskiest substations

**Final check (leave one group out):** remove each group from the full model (M4) and measure the loss,
to confirm which groups matter most.

---

## 6. Open checks and limitations

- **Recording break (F8):** confirm results are similar with and without data before 1399-2.
- **Size proxy:** substation capacity and customer numbers are not in the data;
  substations with no outages do not appear at all.
- **Reporting bias:** most faults are known only when reported (mostly by customers);
  night and weekend faults may be under-recorded.
- **Missing fault reasons (48%)** limit the "last fault reason" input.
- **No weather data** in this study; the seasonal signal is captured only by the calendar.
