# Brainage---DL

# ADNI Dataset Documentation

## Overview

The **Alzheimer's Disease Neuroimaging Initiative (ADNI)** is a large-scale, multi-site longitudinal study launched in 2004 to develop clinical, imaging, genetic, and biochemical biomarkers for the early detection and tracking of Alzheimer's disease (AD). This directory contains neuropsychological assessment data spanning ADNI1 through ADNI4, covering approximately 2005–2026.


## Study Metadata

### ADNI Phases

| Phase | Approximate Period | Notes |
|-------|--------------------|-------|
| ADNI1 | 2004–2009 | Original cohort |
| ADNI2 | 2011–2016 | Expanded cohort, added Go study |
| ADNI3 | 2016–2022 | Focus on tau PET and other biomarkers |
| ADNI4 | 2022–present | Emphasis on underrepresented populations |

### Participant Identifiers

- **PTID** (Participant ID): Format `XXX_S_XXXX`
  - `XXX` = Site code (e.g., `041` = site 41)
  - `S` = fixed separator
  - `XXXX` = unique subject number (e.g., `1412`)
  - Example: `041_S_1412`
- **RID** (Research ID): Integer shorthand for the subject, used as a join key across files.
- **SITEID**: Integer site identifier.

### Visit Codes

| VISCODE | Meaning |
|---------|---------|
| `bl` | Baseline |
| `m06` | 6 months from baseline |
| `m12` | 12 months from baseline |
| `m18` | 18 months from baseline |
| `m24` | 24 months from baseline |
| `m30` | 30 months from baseline |
| `m36` | 36 months from baseline |
| `m48` | 48 months from baseline |
| `4_init` | ADNI4 initial visit |
| `4_m12` | ADNI4 — 12 months |
| `4_m24` | ADNI4 — 24 months |

`VISCODE2` is an alternative representation of the visit code used in some ADNI data releases; it often matches `VISCODE` or uses a standardized version.

---

## File: ADAS_21Feb2026.csv

### Purpose

Contains **ADAS-cog (Alzheimer's Disease Assessment Scale — Cognitive Subscale)** summary scores for each participant at each visit. The ADAS-cog is one of the primary cognitive outcome measures in ADNI.

- **Rows:** 12,958
- **Columns:** 16
- **Downloaded:** February 21, 2026

### Column Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `PHASE` | String | ADNI study phase (e.g., `ADNI1`, `ADNI2`, `ADNI3`, `ADNI4`) |
| `PTID` | String | Participant ID in `XXX_S_XXXX` format |
| `RID` | Integer | Research ID — join key with ITEM.csv |
| `VISCODE` | String | Visit code (e.g., `bl`, `m12`) — join key with ITEM.csv |
| `VISCODE2` | String | Alternative/standardized visit code |
| `VISDATE` | Date (`YYYY-MM-DD`) | Date of the visit |
| `TOTSCORE` | Float | **ADAS-cog 11-item total score** (range 0–70; higher = more impaired) |
| `TOTAL13` | Float | **ADAS-cog 13-item total score** (range 0–85; adds delayed recall and number cancellation items) |
| `ID` | Integer | Internal record ID |
| `SITEID` | Integer | Site identifier |
| `USERDATE` | Date (`YYYY-MM-DD`) | Date the record was entered by the data user |
| `USERDATE2` | String | Alternative user entry date field |
| `DD_CRF_VERSION_LABEL` | String | Version label of the Case Report Form used |
| `LANGUAGE_CODE` | String | Language of administration (`e` = English) |
| `HAS_QC_ERROR` | Integer (0/1) | Quality control flag: `1` = record has a known QC issue |
| `update_stamp` | DateTime (`YYYY-MM-DD HH:MM:SS`) | Timestamp of the most recent update to this record |

### Score Interpretation

| Score | TOTSCORE Range | TOTAL13 Range |
|-------|----------------|---------------|
| Items included | 11 core items | 13 items (11 + delayed word recall + number cancellation) |
| Healthy elderly (typical) | ~5–10 | ~8–14 |
| Mild Cognitive Impairment | ~10–18 | ~14–24 |
| Alzheimer's Disease | ~18+ | ~24+ |

Higher scores indicate greater cognitive impairment.

### Sample Row

```
PHASE,    PTID,         RID,  VISCODE, VISCODE2, VISDATE,     TOTSCORE, TOTAL13, ...
ADNI1,    041_S_1412,   1412, m12,     m12,      2008-07-28,  10.33,    16.33,   ...
```

---

## File: ITEM.csv

### Purpose

Contains **item-level responses** for a battery of neuropsychological assessments administered at each visit. Each row represents one participant-visit; the 766 columns capture individual test item scores across 11 cognitive test batteries.

- **Rows:** 5,341
- **Columns:** 766
- **Note:** Rows with `RID = 9999` are placeholder/template rows and should be excluded from analysis.

### Subject Identifier Columns

| Column | Type | Description |
|--------|------|-------------|
| `RID` | Integer | Research ID — join key with ADAS_21Feb2026.csv |
| `VISCODE` | String | Visit code — join key with ADAS_21Feb2026.csv |
| `ExamDate` | Date (`MM/DD/YYYY`) | Date of examination |
| `update_stamp` | DateTime | Timestamp of last record update |

### Test Batteries

#### 1. ADAS-cog (`ADAS_Q*`)

The Alzheimer's Disease Assessment Scale — Cognitive Subscale. Columns capture individual word-list items, task scores, and responses for each subscale.

| Column Pattern | Sub-items | Description |
|----------------|-----------|-------------|
| `ADAS_Q1_T*_WL*_W*_<word>` | 3 trials × 10 words × 2 lists | **Word Recall Task**: 10-word list read aloud; participant immediately recalls after each trial; 3 trials (T1–T3); two parallel lists (WL1, WL2); scored as number of words NOT recalled (0–10 per trial) |
| `ADAS_Q2a`–`ADAS_Q2e` | 5 commands | **Following Commands**: 5 verbal commands of increasing complexity (e.g., "Make a fist with your right hand"); scored as number of commands failed (0–5) |
| `ADAS_Q3a`–`ADAS_Q3d` | 4 figures | **Constructional Praxis**: copy 4 geometric figures (circle, overlapping rectangles, diamond, cube); each element scored for accuracy |
| `ADAS_Q4_TimeBegan` | — | **Delayed Word Recall**: free recall of Q1 word list administered ~5 min after trial 3 of Q1 (interval filled by Q2 Commands and Q3 Constructional Praxis); `Q4_TimeBegan` records administration time |
| `ADAS_Q5a_<object>` | 12 objects | **Naming Objects**: confrontation naming of 12 pictured objects (Flower, Bed, Whistle, Pencil, Rattle, Mask, Scissors, Comb, Wallet, Harmonica, Stethoscope, Tongs) |
| `ADAS_Q5b_<finger>` | 5 fingers | **Naming Fingers**: name 5 fingers (Thumb, Index, Middle, Ring, Pinky) |
| `ADAS_Q6a`–`ADAS_Q6e` | 5 steps | **Ideational Praxis**: 5-step mailing task — (1) fold paper to fit envelope, (2) put paper in envelope, (3) seal envelope, (4) address envelope to yourself, (5) show where stamp goes; each component scored independently |
| `ADAS_Q7a`–`ADAS_Q7h` | 8 items | **Orientation**: day of week, date, month, year, season, time of day, place, city/state; 1 error point per missed item (0–8) |
| `ADAS_Q8_WL*_REC_W*_<word>` | 24 items (12 target + 12 distractor) | **Word Recognition Memory**: separate 24-word recognition list (different words from Q1); scored as errors (misses + false positives) |
| `ADAS_Q9` | Single rater score | **Remembering Test Instructions**: ability to remember task instructions without reminders; 0–5 (0 = no difficulty) |
| `ADAS_Q10` | Single rater score | **Spoken Language Ability**: overall quality of speech production; 0–5 (0 = normal) |
| `ADAS_Q11` | Single rater score | **Word Finding Difficulty in Spontaneous Speech**; 0–5 |
| `ADAS_Q12` | Single rater score | **Comprehension of Spoken Language**; 0–5 |
| `ADAS_Q13a`, `Q13b`, `Q13c` | 3 sub-scores | **Number Cancellation** (13-item version only): `Q13a` = number of correct targets crossed out, `Q13b` = commission errors (non-target numbers crossed out), `Q13c` = number of times participant needed to be reminded/redirected to the task |

Item scores vary by subscale: word recall items are 0 (recalled) or 1 (not recalled); rater-scored language/behavior items (Q9–Q12) use a 0–5 scale (higher = more impaired); timing items are in seconds.

#### 2. ANART (`ANART_Q*`)

The **American/National Adult Reading Test** — an estimate of premorbid intelligence based on pronunciation of 50 irregular English words.

| Column Pattern | Description |
|----------------|-------------|
| `ANART_Q1` – `ANART_Q50` | 50 individual word items; `1` = correct pronunciation, `0` = incorrect |

Higher correct scores indicate higher estimated premorbid IQ.

#### 3. AVLT (`AVLTA_*`, `AVLTB_*`)

The **Rey Auditory Verbal Learning Test** — measures verbal learning and memory across repeated trials.

| Column Pattern | Description |
|----------------|-------------|
| `AVLTA_WL1a_T1_W*_<word>` | List A, Trial 1, individual word recalled (e.g., `drum`, `curtain`) |
| `AVLTA_WL1a_T2_*` – `T5_*` | List A, Trials 2–5 (learning trials) |
| `AVLTA_WL1a_T6_*` | List A, Trial 6 (short delay free recall after List B) |
| `AVLTB_WL2a_*` | List B (interference list, one trial) |
| `AVLTB_WL2b_*` | List B recognition items |
| `AVLTA_*_DelayRecall` | Long-delay free recall of List A |
| `AVLTA_*_Recognition` | Recognition hits and false positives |

Items are binary (1 = word recalled, 0 = not recalled). Trial-level totals are also present.

#### 4. Boston Naming Test (`BosNam_Q*`)

A confrontation naming test with 59 line-drawn objects (or 30-item version). Tests language and semantic memory.

| Column Pattern | Description |
|----------------|-------------|
| `BosNam_Q1` – `BosNam_Q59` | Individual items; typically scored for spontaneous correct naming, cued naming, or error |

#### 5. Category Fluency (`CatFlu_*`)

Measures semantic memory by counting words generated in a category within 60 seconds.

| Column | Description |
|--------|-------------|
| `CatFlu_Animal_Total` | Total animals named |
| `CatFlu_Animal_Perseverations` | Repeated animal names (errors) |
| `CatFlu_Vegetable_Total` | Total vegetables named |
| `CatFlu_Vegetable_Perseverations` | Repeated vegetable names (errors) |

#### 6. Clock Drawing Test (`CDT_Q*`)

Tests visuospatial and executive function by scoring elements of a drawn clock.

| Column Pattern | Description |
|----------------|-------------|
| `CDT_Q1pt1` – `CDT_Q1pt5` | Scoring sub-elements for clock face (e.g., circle, numbers) |
| `CDT_Q2pt1` – `CDT_Q2pt5` | Scoring sub-elements for hands and time setting |

Each sub-element is scored 0 or 1; total scores reflect overall drawing accuracy.

#### 7. Digit Span (`DSFor_*`, `DSBac_*`)

From the WAIS-R. Measures auditory attention and working memory.

| Column Pattern | Description |
|----------------|-------------|
| `DSFor_Q1a` – `DSFor_Q6b` | Forward digit span trials (a = first sequence, b = second sequence per length) |
| `DSFor_Length` | Longest forward span achieved |
| `DSBac_Q1a` – `DSBac_Q6b` | Backward digit span trials |
| `DSBac_Length` | Longest backward span achieved |

Items are scored 1 (correct) or 0 (incorrect). Span length is recorded separately.

#### 8. Logical Memory (`LogMemIA_*`, `LogMemIIA_*`)

From the Wechsler Memory Scale. Assesses prose memory via story recall.

| Column | Description |
|--------|-------------|
| `LogMemIA_ImmediateScore` | Story A immediate recall score (number of idea units recalled) |
| `LogMemIA_*` | Individual idea units for Story A immediate recall |
| `LogMemIIA_DelayedScore` | Story A delayed recall score (~30-minute delay) |
| `LogMemIIA_*` | Individual idea units for Story A delayed recall |

Scores reflect the number of story elements (idea units) correctly recalled.

#### 9. MMSE (`MMSE_Q*`)

The **Mini-Mental State Examination** — a widely used 30-point cognitive screen assessing orientation, memory, attention, language, and visuospatial skill.

| Column Pattern | Description |
|----------------|-------------|
| `MMSE_Q1` – `MMSE_Q30` | Individual MMSE items (each scored 0 or 1) |

Total score ranges 0–30; scores ≤ 23 typically indicate cognitive impairment. Note: item-level responses allow reconstruction of domain subscores.

#### 10. Trail Making Test (`TMT_*`)

Assesses processing speed (Part A) and executive function/cognitive flexibility (Part B).

| Column | Description |
|--------|-------------|
| `TMT_PtA_Complete` | Time (seconds) to complete Trails A (connect numbers 1–25 in order) |
| `TMT_PtB_Complete` | Time (seconds) to complete Trails B (alternate numbers and letters) |
| `TMT_PtA_Commissions` | Errors of commission on Part A |
| `TMT_PtA_Omissions` | Errors of omission on Part A |
| `TMT_PtB_Commissions` | Errors of commission on Part B |
| `TMT_PtB_Omissions` | Errors of omission on Part B |

Lower completion times and fewer errors indicate better performance.

#### 11. WAIS-R (`WAISR_*`)

The **Wechsler Adult Intelligence Scale — Revised**. In ADNI, typically only a subset (e.g., Digit Symbol Substitution) is administered.

| Column | Description |
|--------|-------------|
| `WAISR_Score` | Summary score for the administered WAIS-R subtest |

---
