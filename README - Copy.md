# Lost & Found Matcher
### A Weighted Similarity-Based Item Matching System

*Computational Thinking and Programming (CTSP): first-year team project (3 members)*

---

## 1. Project Introduction

**Lost & Found Matcher** is a menu-driven Python application that helps a college (or any organisation) match **lost-item reports** with **found-item reports**.

It doesn't just store records. Its main feature is a **weighted similarity-based matching algorithm**. The algorithm compares a lost item with every found item and gives each pair a **match score from 0 to 100%**. It then ranks the possible matches from most to least likely.

The project uses only standard Python 3 and its built-in libraries (`csv`, `difflib`, `datetime`, `os`, `string`, `unittest`). No installation, internet connection or paid service is needed.

---

## 2. Problem Identification

- People often lose belongings on campus: earphones, wallets, ID cards, keys, bottles and calculators.
- The people who find these items report them separately, often to a different person, at a different place and time.
- The two kinds of reports describe the same object in different ways. For example:
  - *"black boAt earbuds"* vs *"Bluetooth earphones in a black case"*
  - *"Room 204 Academic Block"* vs *"Academic Block Room 204"*
  - *"Grey"* vs *"Gray"*, or *"Milton"* vs *"Miltn"*
- Checking every lost report against every found report by hand is slow. With 20 lost and 30 found items there are 600 pairs to check, and it's easy to miss a match.

## 3. Problem Statement

> Design and develop a Python application that records lost and found item reports, automatically compares every lost item with every found item using a transparent weighted similarity algorithm, and ranks the most likely matches, while clearly stating that a high score indicates similarity and not confirmed ownership.

## 4. Objectives

1. Record lost and found items with unique IDs and validated input.
2. Store records permanently in CSV files.
3. Compare items attribute by attribute: category, location, brand, colour, date and description.
4. Calculate a weighted match score between 0 and 100%.
5. Rank potential matches in descending order and label each one with a confidence level.
6. Explain every score, so that users understand *why* two items match.
7. Search, update, delete and resolve records.
8. Produce summary statistics: totals, resolved vs. open, potential matches and the most common categories.
9. Test the algorithm with automated tests and realistic sample data.

## 5. Scope

**In scope**
- A single-computer, terminal-based application.
- Lost and found reports with 13 fields each, stored in CSV files.
- A rule-based weighted matching algorithm using `difflib` for text similarity.
- Search, update, delete, resolve, statistics and score explanations.

**Out of scope**
- Photos of items, user log-in, online access and notifications (SMS or email).
- Machine learning or AI APIs. This is a deliberate choice, so that every score can be explained by hand.
- Verifying ownership. A staff member must still check distinctive features before handing over an item.

## 6. Proposed Solution

The application is divided into **three modules**, one for each team member. A small shared helper file supports all three.

| Module | File | Responsibility |
|---|---|---|
| Module 1: Data Input & Record Management | `data_manager.py` | Reporting items, unique IDs, input validation, CSV reading/writing, update, delete, resolve |
| Module 2: Matching Algorithm | `matching_engine.py` | Attribute comparison, text similarity, date comparison, weighted score, confidence level |
| Module 3: Search, Ranking & Reporting | `reports.py` | Ranking (insertion sort), match display with percentage bars, search, tables, statistics |
| Shared helpers | `utils.py` | Coloured messages, headings, validated input, text normalisation, date parsing |
| Entry point | `main.py` | Main menu that connects all modules |

How the modules work together:

```
                 ┌──────────────┐
                 │   main.py    │  (main menu)
                 └──────┬───────┘
         ┌──────────────┼───────────────┐
         ▼              ▼               ▼
 ┌───────────────┐ ┌─────────────┐ ┌──────────────────┐
 │data_manager.py│ │ reports.py  │ │matching_engine.py│
 │  (Module 1)   │◄┤ (Module 3)  ├►│   (Module 2)     │
 └──────┬────────┘ └─────────────┘ └──────────────────┘
        ▼                 all modules use utils.py
 data/*.csv files
```

- `reports.py` asks `data_manager.py` for the records and asks `matching_engine.py` to score each pair.
- `matching_engine.py` doesn't read files or ask for input. It only receives two dictionaries and returns a result. This makes it easy to test and to reuse.

## 7. System Workflow

```
START
  │
  ▼
Check weights add up to 100 ──No──► show error, STOP
  │Yes
  ▼
Create data folder / CSV files if missing
  │
  ▼
┌──────────── MAIN MENU ◄───────────────────────────────┐
│ 1 Report Lost   2 Report Found   3 Find Matches       │
│ 4 Search        5 View All       6 Manage Records     │
│ 7 Reports       8 How scoring works   9 Exit          │
└───────────────────────────────────────────────────────┘
  │
  ├─1/2─► generate ID ► enter & validate details ► confirm ► save to CSV
  │        (after a lost report: "Look for matches now?")
  ├─3───► choose Lost ID ► score against every OPEN found item
  │        ► insertion sort (high → low) ► show top 5 (≥30%) with bars
  │        ► save results to match_results.csv ► optional score breakdown
  ├─4───► choose field ► linear search in lost + found ► table ► view a record
  ├─5───► tables of all lost and found items ► view a record
  ├─6───► update / delete / mark resolved (links lost + found IDs)
  ├─7───► totals, open vs resolved, potential matches, category frequency
  ├─8───► explanation of weights and rules
  └─9───► EXIT
```

## 8. Algorithm Explanation

### 8.1 Formula

```
Match Score = Σ (Attribute Weight × Attribute Similarity)
```

- Each **similarity** is a number between **0.00** (completely different) and **1.00** (identical).
- The **weights** add up to **100**, so the score is always between **0 and 100%**.
- All weights and thresholds are set in **one place**: the `CONFIGURATION` section at the top of `matching_engine.py`.

| Attribute | Weight | How the similarity is calculated |
|---|---|---|
| Category | 25 | Exact match → 1.0; different → 0.0. Categories are chosen from a fixed list, so they can be compared exactly. |
| Location | 20 | Same words in any order → 1.0. Otherwise: average of `difflib` ratio (on sorted words) and word overlap, capped at 0.95. Similar places get a partial score; unrelated places get a low score. |
| Brand | 15 | Exact match (ignoring case) → 1.0. Minor spelling difference (difflib ratio ≥ 0.80) → the ratio. One name inside the other → 0.8. Otherwise → 0.0. |
| Colour | 15 | Same as brand, plus colour synonyms (`grey` = `gray`, `golden` = `gold`). For example, `Navy Blue` vs `Blue` → 0.8. |
| Date | 15 | Same day → 1.00; 1 day apart → 0.67; 2 days → 0.33; more → 0.00. |
| Description | 10 | Item name + description + features are cleaned, then: average of `difflib` ratio and word overlap. |

### 8.2 Text cleaning (normalisation)

Before descriptions are compared, the `prepare_words()` function:
1. Converts the text to **lowercase**.
2. Replaces **punctuation** with spaces and removes extra spaces.
3. Removes **stop words** such as *a, the, with, in, of*.
4. Replaces **synonyms** with one common word: *earbuds → earphones*, *bluetooth → wireless*, *backpack/rucksack → bag*, *mobile/smartphone → phone*, *hoodie/hooded → sweatshirt*.
5. Removes a **plural "s"**: *keys → key*.
6. **Sorts** the words, so that word order doesn't matter.

This is how *"Black boAt Airdopes wireless earbuds"* and *"Bluetooth earbuds in a black case"* are recognised as similar even though they are worded differently.

### 8.3 Handling missing or invalid data

If an attribute is **missing** (empty, "Unknown", "N/A") or **invalid** (an impossible date) in either report:
- That attribute is reported as *"Missing/invalid data - no points"* and earns **0 points**.
- Its weight is **not** given to the other attributes.

So **missing data can only lower a score. It can never inflate it.** If the weight were spread over the remaining attributes, two items that only share a category and colour could wrongly reach 100%. The screen also shows *"Attributes with usable data: 5 of 6"* so that the user knows the score is based on less information.

### 8.4 Confidence levels

| Score | Confidence |
|---|---|
| 90 – 100% | VERY HIGH |
| 75 – 89.9% | HIGH |
| 50 – 74.9% | MODERATE |
| below 50% | LOW |

> ⚠️ These percentages measure **similarity between two reports**. They do **not** confirm ownership. Always check distinctive features before returning an item.

### 8.5 Worked example: L001 vs F012

| | Lost L001 | Found F012 |
|---|---|---|
| Category | Electronics | Electronics |
| Location | Central Library | Library Reading Hall |
| Brand | boAt | Boat |
| Colour | Black | Black |
| Date | 10-11-2026 | 11-11-2026 |
| Description | *Black boAt Airdopes wireless earbuds in a charging case. Small scratch on the case lid and a star sticker* | *Bluetooth earbuds in a black case. Sticker on case* |

| Attribute | Working | Similarity | × Weight | Points |
|---|---|---|---|---|
| Category | same | 1.00 | 25 | 25.0 |
| Location | words {central, library} vs {library, reading, hall}: difflib 0.57, overlap 1/2 = 0.50, average | 0.54 | 20 | 10.8 |
| Brand | "boat" = "boat" after lowercase | 1.00 | 15 | 15.0 |
| Colour | same | 1.00 | 15 | 15.0 |
| Date | 1 day apart | 0.67 | 15 | 10.05 |
| Description | difflib 0.62, overlap 5/5 = 1.0 (*earbuds→earphone*, *bluetooth→wireless*) | 0.81 | 10 | 8.1 |
| **Total** | | | | **83.95 → shown as 83.9% (HIGH)** |

(83.95 is shown as 83.9 because Python's `round()` works on binary floating-point numbers, in which 83.95 is stored as 83.9499999…)

### 8.6 Pseudocode

```
FUNCTION calculate_match_score(lost, found)
    similarity["category"]    ← compare_category(lost.category, found.category)
    similarity["location"]    ← compare_location(lost.location, found.location)
    similarity["brand"]       ← compare_brand(lost.brand, found.brand)
    similarity["colour"]      ← compare_colour(lost.colour, found.colour)
    similarity["date"]        ← compare_dates(lost.date, found.date)
    similarity["description"] ← compare_descriptions(text of lost, text of found)

    total ← 0 ; compared ← 0 ; breakdown ← empty list
    FOR EACH attribute IN WEIGHTS
        IF similarity[attribute] is NONE THEN          // missing or invalid data
            points ← 0
        ELSE
            points ← WEIGHTS[attribute] × similarity[attribute]
            compared ← compared + 1
        END IF
        total ← total + points
        add (attribute, weight, similarity, points, note) to breakdown
    END FOR

    keep total between 0 and 100
    score ← round(total, 1)
    RETURN score, classify_confidence(score), compared, breakdown
END FUNCTION

FUNCTION compare_short_text(a, b)            // used for brand and colour
    IF a or b is missing THEN RETURN NONE
    normalise a and b (lowercase, no punctuation), apply synonyms
    IF a = b THEN RETURN 1.0
    ratio ← difflib similarity of a and b
    IF ratio ≥ 0.80 THEN RETURN ratio          // minor spelling difference
    IF a is a whole word of b OR b is a whole word of a THEN RETURN 0.8
    RETURN 0.0
END FUNCTION

FUNCTION compare_dates(a, b)
    IF a or b is not a valid date THEN RETURN NONE
    gap ← |a − b| in days
    IF gap = 0 RETURN 1.00 ; IF gap = 1 RETURN 0.67 ; IF gap = 2 RETURN 0.33
    RETURN 0.0
END FUNCTION

FUNCTION rank_matches(lost, found_list)
    results ← empty list
    FOR EACH found IN found_list
        IF found.status = "Resolved" THEN CONTINUE
        append (found, calculate_match_score(lost, found)) to results
    END FOR
    RETURN insertion_sort(results) by score, highest first
END FUNCTION
```

### 8.7 Flowchart of the matching algorithm

```
            ┌───────────────────────────┐
            │ START: lost item selected │
            └─────────────┬─────────────┘
                          ▼
            ┌───────────────────────────┐
            │ Load all found items       │
            └─────────────┬─────────────┘
                          ▼
            ┌───────────────────────────┐
     ┌─────►│ Next found item?           │──No──────────────┐
     │      └─────────────┬─────────────┘                   │
     │                    │Yes                              ▼
     │                    ▼                   ┌───────────────────────────┐
     │      ◇ Found item resolved? ◇──Yes──┐  │ Insertion sort scores     │
     │                    │No              │  │ (highest first)           │
     │                    ▼                │  └─────────────┬─────────────┘
     │      ┌───────────────────────────┐  │                ▼
     │      │ For each of 6 attributes: │  │  ◇ Any score ≥ 30%? ◇──No──► "No potential
     │      │  data missing?            │  │                │Yes          matches yet"
     │      │   yes → 0 points          │  │                ▼                 │
     │      │   no  → weight×similarity │  │  ┌───────────────────────────┐   │
     │      └─────────────┬─────────────┘  │  │ Show top 5: score, bar,   │   │
     │                    ▼                │  │ confidence; save to CSV   │   │
     │      ┌───────────────────────────┐  │  └─────────────┬─────────────┘   │
     │      │ score = sum of points      │  │                ▼                 │
     │      │ (kept between 0 and 100)   │  │  ┌───────────────────────────┐   │
     │      └─────────────┬─────────────┘  │  │ Optional: show breakdown  │   │
     │                    ▼                │  └─────────────┬─────────────┘   │
     │      ┌───────────────────────────┐  │                ▼                 │
     │      │ classify confidence;       │  │             ( END ) ◄────────────┘
     │      │ add to results list        │  │
     │      └─────────────┬─────────────┘  │
     └────────────────────┴────────────────┘
```

The same flowchart in Mermaid format (renders on GitHub, or paste it into mermaid.live to draw it):

```mermaid
flowchart TD
    A([Start: lost item selected]) --> B[Load all found items]
    B --> C{More found items?}
    C -- Yes --> D{Found item resolved?}
    D -- Yes --> C
    D -- No --> E[Compare 6 attributes]
    E --> F{Attribute data missing?}
    F -- Yes --> G[0 points]
    F -- No --> H[points = weight x similarity]
    G --> I[score = sum of points, 0-100]
    H --> I
    I --> J[Classify confidence, add to results]
    J --> C
    C -- No --> K[Insertion sort: highest score first]
    K --> L{Any score >= 30%?}
    L -- No --> M[Show: no potential matches yet]
    L -- Yes --> N[Show top 5 with bars and confidence]
    N --> O[Save to match_results.csv]
    O --> P[Optional score breakdown]
    M --> Q([End])
    P --> Q
```

## 9. Python Concepts Used

| Concept | Where it is used |
|---|---|
| Variables & data types | `str` (names, IDs), `int` (weights, days), `float` (similarity, score), `bool` (validation results), `None` (missing data) |
| Conditional statements | Menu choices, validation rules, date scoring, confidence levels, missing-data checks |
| Loops | `while True` menus and input retries; `for` loops over records, attributes and words |
| Functions | Every feature is a function with parameters and return values (for example `calculate_match_score`, `generate_id`) |
| Lists | Lists of records, word lists, ranked results, `CONFIDENCE_LEVELS` |
| Dictionaries | Each record is a dictionary; `WEIGHTS`, `SYNONYMS`, `DATE_SIMILARITY`, category counts |
| Tuples | `(found_record, result)` pairs; `(date, message)` returned by `validate_date` |
| Sets | Shared words between descriptions (`set_a & set_b`) |
| Strings | `lower()`, `split()`, `join()`, `replace()`, `startswith()`, `isdigit()`, f-strings, slicing (`item_id[1:]`) |
| Searching | Linear search: `find_record()`, `search_records()` |
| Sorting | Insertion sort written by hand: `sort_by_score()`; built-in `sort()` with a key for category counts |
| File handling | `csv.DictReader` / `csv.DictWriter`, read (`r`), write (`w`) and append (`a`) modes, `with open(...)` |
| Exception handling | `try/except` for `ValueError` (bad numbers or dates), `FileNotFoundError`, `PermissionError`, `OSError`, `csv.Error`, `KeyboardInterrupt`, `EOFError` |
| Modules | Code split into 5 files and imported with `import` / `from ... import` |
| Built-in libraries | `difflib`, `csv`, `datetime`, `os`, `sys`, `string`, `unittest`, `tempfile` |

## 10. File Structure

```
Lost_and_Found_Matcher/
│
├── main.py               ← run this: the main menu
├── data_manager.py       ← Module 1: input, IDs, validation, CSV, update/delete/resolve
├── matching_engine.py    ← Module 2: weighted matching algorithm (all settings at the top)
├── reports.py            ← Module 3: ranking, match display, search, tables, statistics
├── utils.py              ← shared helpers: display, validated input, text and date tools
├── sample_data.py        ← resets the CSV files to the sample records (for demos)
│
├── data/
│   ├── lost_items.csv    ← 11 sample lost reports
│   ├── found_items.csv   ← 16 sample found reports
│   └── match_results.csv ← log of every matching run
│
├── tests/
│   └── test_matching.py  ← 54 automated tests (unittest)
│
├── README.md             ← this file
└── VIVA_GUIDE.md         ← team division, line-by-line algorithm, viva Q&A, checklist
```

`sample_data.py` and `VIVA_GUIDE.md` are additions to the required structure. They make demos repeatable and help with viva preparation.

## 11. Installation and Execution

**Requirements:** Python 3.8 or newer (3.6+ also works). No packages need to be installed.

```bash
# 1. Open a terminal / command prompt in the project folder
cd Lost_and_Found_Matcher

# 2. Run the application
python main.py          # on Windows
python3 main.py         # on macOS / Linux

# 3. Run the automated tests
python -m unittest discover tests -v

# 4. (Optional) Reset the data to the original sample records before a demo
python sample_data.py
```

Tips:
- For the best look, use **Windows Terminal**, **PowerShell**, the **VS Code terminal**, or the macOS/Linux terminal. Colours are switched off automatically in IDLE, where they cannot be shown.
- Don't keep the CSV files open in Excel while the program is running. Windows locks open files, and the program will show a *"file is open in another program"* message.
- Dates are typed as **DD-MM-YYYY** (for example `10-11-2026`). Type **T** for today's date.

## 12. Sample Input and Output

### Main menu
```
================================================================
                      LOST & FOUND MATCHER
================================================================
  Records: 11 lost | 16 found

  1. Report Lost Item
  2. Report Found Item
  3. Find Potential Matches
  4. Search Records
  5. View All Records
  6. Manage Records
  7. Generate Reports
  8. How the Matching Score Works
  9. Exit

Enter your choice: 3
```

### Finding matches for L001
```
================================================================
                       POTENTIAL MATCHES
================================================================
Lost Item ID : L001
Item         : Black Wireless Earphones  (Electronics)
Lost at      : Central Library on 10-11-2026
----------------------------------------------------------------

1. Found ID: F004  -  Black Wireless Earphones
   Match Score: ████████████████████████░  97.4%
   Confidence : VERY HIGH
   Found at   : Central Library 2nd Floor on 10-11-2026

2. Found ID: F012  -  Black Earbuds
   Match Score: █████████████████████░░░░  83.9%
   Confidence : HIGH
   Found at   : Library Reading Hall on 11-11-2026

3. Found ID: F009  -  Black Earphones
   Match Score: █████████████░░░░░░░░░░░░  53.0%
   Confidence : MODERATE
   Found at   : Canteen on 12-11-2026

4. Found ID: F003  -  Black Mobile Phone
   Match Score: ███████████░░░░░░░░░░░░░░  45.8%
   Confidence : LOW
   Found at   : Main Canteen on 23-11-2026

5. Found ID: F007  -  Black Laptop Charger
   Match Score: ███████████░░░░░░░░░░░░░░  45.3%
   Confidence : LOW
   Found at   : Computer Lab 3 on 20-11-2026

================================================================
[i] Scores show how SIMILAR the reports are. They do not prove ownership -
[i] always verify the item's distinctive features before returning it.
[OK] Results saved to data/match_results.csv
```

### Score breakdown (L001 vs F012)
```
Score breakdown: L001 vs F012
----------------------------------------------------------------
  Attribute   Lost             Found             Sim. x Wt =   Pts
----------------------------------------------------------------
  Category    Electronics      Electronics       1.00 x 25 =  25.0
              -> Exact match
  Location    Central Library  Library Readin..  0.54 x 20 =  10.8
              -> Partial match
  Brand       boAt             Boat              1.00 x 15 =  15.0
              -> Exact match
  Colour      Black            Black             1.00 x 15 =  15.0
              -> Exact match
  Date        10-11-2026       11-11-2026        0.67 x 15 =  10.1
              -> Partial match (1 day(s) apart)
  Description (text)           (text)            0.81 x 10 =   8.1
              -> Partial match
----------------------------------------------------------------
  TOTAL MATCH SCORE                                    83.9%
  Attributes with usable data: 6 of 6
```

### No potential matches (L007, silver ring)
```
Lost Item ID : L007
Item         : Silver Ring  (Jewellery & Accessories)
Lost at      : Girls Hostel Block B on 08-11-2026
----------------------------------------------------------------
[!] No potential matches found yet.
[i] No found item scored 30% or more. Please check again when new found items are reported.
```

### Input validation while reporting
```
* Item name (e.g. Wireless Earphones):
[ERROR] This field cannot be empty. Please try again.
Choose a number: 0
[ERROR] Please enter a number from 1 to 11.
* Date it was lost (DD-MM-YYYY, or T for today): 31-02-2026
[ERROR] Invalid date. Use DD-MM-YYYY, for example 10-11-2026.
* Date it was lost (DD-MM-YYYY, or T for today): 01-01-2099
[ERROR] The date cannot be in the future.
* Description: red umbrella
[ERROR] Please describe the item in at least 3 words.
* Contact (10-digit phone or email): 12345
[ERROR] Enter a 10-digit phone number or a valid email address.
```

### Statistics report (menu option 7)
```
Summary
----------------------------------------------------------------
  Total lost items reported       : 11
  Total found items reported      : 16
  Lost items  - open / resolved   : 10 / 1
  Found items - open / resolved   : 15 / 1
  Potential matches (>= 50%)      : 13
  Resolution rate                 : █░░░░░░░░░░░░░░░░░░░ 7.4%

Most frequently reported categories
----------------------------------------------------------------
  Electronics             ████████████████████ 9
  Bags                    ███████              3
  Wallets & Purses        ███████              3
  ...

Open lost items with potential matches
----------------------------------------------------------------
  L001 -> best: F004   97.4%  VERY HIGH
  L002 -> best: F001   89.7%  HIGH
  L003 -> best: F002   86.2%  HIGH
  L004 -> best: F005  100.0%  VERY HIGH
  ...
Open lost items with no potential match yet
----------------------------------------------------------------
  L007
```

## 13. Testing Details

### 13.1 Automated tests

`tests/test_matching.py` contains **54 tests** written with Python's built-in `unittest` module. **All 54 pass.**

```
$ python -m unittest discover tests
......................................................
----------------------------------------------------------------------
Ran 54 tests in 0.08s

OK
```

### 13.2 Test situations covered

| Situation | Sample data / test | Result |
|---|---|---|
| Exact match | L004 ↔ F005 (Grey/Gray, words in a different order) | **100.0%** VERY HIGH |
| Near-exact match | L001 ↔ F004 | **97.4%** VERY HIGH |
| Similar description, different wording | L001 ↔ F012 (*earbuds/Bluetooth* vs *earphones/wireless*) | **83.9%** HIGH, ranked 2nd |
| Brand spelling mistake | L002 ↔ F001 (*Milton* vs *Miltn*, brand similarity 0.91) | **89.7%** HIGH |
| Different brands | L006 ↔ F007 (*Dell* vs *HP*): brand earns 0 | **79.2%** HIGH |
| Different brand ranks lower | L003: F002 (Woodland) 86.2% above F010 (Wildcraft) 78.2% | ✔ |
| Different locations | *Canteen* vs *Central Library*: similarity 0.14 | low ✔ |
| Similar locations | *Canteen* vs *Main Canteen*: 0.87 | partial ✔ |
| Dates 1 or 2 days apart | L002/F001 (1 day → 0.67), L003/F002 (2 days → 0.33) | ✔ |
| Dates more than 2 days apart | L008 ↔ F008 (3 days → 0 date points) | **83.2%** HIGH |
| Missing data | L005 ↔ F006 and L009 ↔ F011 (no brand) | score lowered by 15, never inflated ✔ |
| No potential matches | L007 silver ring (best score 19%) | "No potential matches found yet" ✔ |
| Resolved items are skipped | F016 is not compared with L011 | ✔ |
| Invalid user inputs | empty fields, letters in menus, 31-02-2026, future dates, short descriptions, bad phone numbers | error message, then the user is asked again ✔ |
| Duplicate IDs in CSV | a duplicated F004 row added by hand | warning shown, extra copy ignored ✔ |
| Empty records | all CSV files removed or empty | the program creates new files and shows "(no records)" ✔ |
| IDs never reused | L001, L002, L005 exist → next ID is L006 | ✔ |
| Commas in text | "Room 204, Academic Block" saved and reloaded correctly | ✔ |
| Input ends suddenly / Ctrl+C | input ends in the middle of a report | "Program closed" message, no crash ✔ |
| File open in Excel | `PermissionError` | friendly message instead of a crash ✔ |

### 13.3 Manual testing done

Every menu option was run with scripted keyboard input: reporting with invalid values, finding matches, score breakdowns, all six search types, viewing records, update (pressing Enter keeps old values), delete (removes the link from the paired record), resolve (links a lost ID with a found ID), re-open, reports and the scoring explanation.

## 14. Limitations

1. **Similarity is not proof.** Two different black chargers left in the same lab on the same day will score high. A staff member must check distinctive features.
2. **A fixed synonym list.** Only the synonyms in `SYNONYMS` are recognised. Words with a similar meaning that are not in the list (for example *pouch* vs *case*) are treated as different.
3. **difflib compares characters, not meaning.** Location names that are spelled similarly but are far apart (*Block A* vs *Block B*) get a high partial score.
4. **Fixed weights.** The weights are the same for every category, although brand matters more for a phone than for keys.
5. **A missing brand caps the score at 85%**, even when everything else matches perfectly (for example ID cards, which have no brand).
6. **The date rule ignores direction.** A found date that is earlier than the lost date is treated the same way as a later one.
7. **Single user, local files.** CSV files are not safe if two people edit them at the same time, and there is no log-in.
8. **No photos.** Many items are easier to recognise from a picture.

## 15. Future Improvements

1. Category-specific weights (for example, a higher brand weight for Electronics).
2. A larger synonym dictionary loaded from a CSV file that staff can edit.
3. A rule that a found date must be on or after the lost date, with a small allowance for mistakes.
4. A list of known campus locations and the distances between them (Block A is next to Block B).
5. Automatic SMS or email alerts when a new found item scores above 75% against an open lost report.
6. A graphical interface with Tkinter, or a small web interface.
7. An SQLite database (built into Python) instead of CSV files, for safer multi-user access.
8. Photo upload, and a staff log-in with a history of who changed each record.

---

## Team Division (summary)

| Member | Module | Files |
|---|---|---|
| Member 1 | Data Input & Record Management | `data_manager.py`, input helpers in `utils.py`, `sample_data.py` |
| Member 2 | Matching Algorithm & Similarity Calculation | `matching_engine.py`, text/date helpers in `utils.py`, `tests/test_matching.py` |
| Member 3 | Search, Ranking, Reports & User Interface | `reports.py`, `main.py`, display helpers in `utils.py` |

See **VIVA_GUIDE.md** for what each member should understand and be able to demonstrate.
