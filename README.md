# Crossword — CSP Solver with Backtracking

**Generate a filled crossword puzzle by formulating it as a Constraint Satisfaction Problem and solving it with AC-3 arc consistency + backtracking search with smart variable ordering.**

## The Problem

Given a crossword grid structure (which cells are blank, and where words go across/down) and a word list, fill the grid so that every word slot is assigned a valid word, no two slots share the same word, and overlapping cells have matching letters.

## What It Does

Models the crossword as a CSP:
- **Variables**: each word slot (defined by start position, direction, length)
- **Domains**: all words of the correct length from the word list
- **Constraints**: overlapping cells must have the same letter; no word used twice

Solves it with:
1. **AC-3 arc consistency**: prune domains by removing words that can't satisfy any word in the neighbouring slot's domain. Runs before search to cut down the problem size.
2. **Backtracking search** with:
   - **MRV** (Minimum Remaining Values): try the variable with the fewest valid words first
   - **Degree heuristic** as tiebreaker: prefer variables with more constraints (more neighbours)
   - **Least-constraining value**: for each variable, order domain values by how few options they eliminate for neighbours

## My Role

Solo — implemented `enforce_node_consistency`, `revise`, `ac3`, `assignment_complete`, `consistent`, `order_domain_values`, `select_unassigned_variable`, and `backtrack` in `generate.py`.

## Tech Stack

`Python` · `PIL` (Pillow, for image output) · CSP / backtracking search

## The Hard Part

The interaction between AC-3 and backtracking: AC-3 must be re-run (as "inference") after each variable assignment during backtracking — because assigning a value to one variable can make previously valid values in neighbours' domains inconsistent. Without this, the algorithm misses propagation opportunities and explores far more of the search space.

Also: MRV + degree + LCV heuristics together make the difference between solving a 15×15 grid in milliseconds vs. seconds — the heuristics prune branches that pure backtracking would explore.

## How to Run

```bash
python generate.py data/structure1.txt data/words1.txt output.png
python generate.py data/structure2.txt data/words2.txt
```

## What I Learned

Smart variable and value ordering in CSP can reduce search time by orders of magnitude. The "fail-first" principle (MRV) catches infeasible assignments early before you've wasted time filling out other variables. AC-3 as inference after each assignment is essentially look-ahead — it converts backtracking from a pure search into a propagation + search hybrid.

---

*CS50 AI with Python — Week 3: Optimization*
