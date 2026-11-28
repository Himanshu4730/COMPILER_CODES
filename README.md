# Compiler Design Parsers in Python

A comprehensive, standalone collection of **Lexical Analysis** and **Top-Down / Bottom-Up** syntax analysis algorithms implemented in Python. Designed for Google Colab and local Python environments, each module includes theoretical explanations, automated parsing table generation, canonical item set construction, and step-by-step stack execution traces.

---

## Implemented Algorithms

### 1. Lexical Analysis
* **Lexical Analyzer (Scanner):** Converts source code into tokens using prioritized regular-expression patterns (keywords, identifiers, integers, floats, strings, operators, delimiters). It follows the maximal munch rule, discards whitespace and comments, tracks line and column numbers, builds a symbol table of identifiers, and reports lexical errors for illegal characters.

### 2. Top-Down Parsing
* **FIRST and FOLLOW Sets:** Recursively computes `FIRST` and `FOLLOW` sets for context-free grammars (including $\epsilon$-productions).
* **Recursive Descent Parser:** Implements one function per non-terminal for a left-recursion-free expression grammar, with an indented trace of every production applied and every token matched.
* **Backtracking Parser:** Tries each production alternative in order and undoes failed attempts, so it can parse non-LL(1) grammars such as $S \to aSb \mid ab$. The trace shows every `Try`, `FAIL` and `BACKTRACK` step.
* **LL(1) Predictive Parser:** Constructs the $M[A, a]$ predictive parsing table and traces leftmost derivations on input strings.

### 3. Bottom-Up Parsing
* **Shift-Reduce Parser:** Demonstrates the general stack-and-input-buffer method with `Shift`, `Reduce`, `Accept` and `Error` actions. A naive "always reduce" strategy on an ambiguous grammar shows why precedence and lookahead are needed.
* **Operator Precedence Parser:** Uses terminal precedence relations ($\lessdot, \doteq, \gtrdot$) to shift and reduce arithmetic expressions.
* **LR(0) Parser:** Builds the canonical collection of LR(0) items (`CLOSURE` and `GOTO`) and constructs zero-lookahead parsing tables.
* **SLR(1) Parser (Simple LR):** Resolves LR(0) conflicts by restricting reductions to terminals in `FOLLOW(A)`.
* **CLR(1) Parser (Canonical LR):** Builds LR(1) item sets with 1-token lookaheads $[A \to \alpha \cdot \beta, a]$ for full deterministic context-free grammar coverage.
* **LALR(1) Parser (Look-Ahead LR):** Merges CLR(1) states sharing identical LR(0) cores to minimize table size while preserving lookahead precision.

---

## Comparison Overview

| Parser | Direction | Lookahead | Decision / Reduction Rule | State Count |
| :--- | :--- | :--- | :--- | :--- |
| **Recursive Descent** | Top-Down | 1 token | One function per non-terminal; lookahead selects the production | — |
| **Backtracking** | Top-Down | None (tries alternatives) | Try a production, restore input on failure, try the next | — |
| **LL(1)** | Top-Down | 1 token | `FIRST(α)` & `FOLLOW(A)` | — |
| **Shift-Reduce (general)** | Bottom-Up | Depends on method | Shift a token or reduce a handle on top of the stack | — |
| **Operator Precedence** | Bottom-Up | 1 token | Precedence relations (`<`, `=`, `>`) | — |
| **LR(0)** | Bottom-Up | 0 tokens | All terminals | Minimal |
| **SLR(1)** | Bottom-Up | 1 token | `FOLLOW(A)` | Minimal |
| **CLR(1)** | Bottom-Up | 1 token | Exact item lookahead $a$ | Largest |
| **LALR(1)** | Bottom-Up | 1 token | Merged item lookaheads | Minimal |

---

## Notebook Structure

| # | Section | Type |
| :--- | :--- | :--- |
| 1 | Lexical Analyzer (Scanner) | Lexical Analysis |
| 2 | FIRST and FOLLOW Sets | Top-Down |
| 3 | Recursive Descent Parser | Top-Down |
| 4 | Backtracking Parser | Top-Down |
| 5 | LL(1) Predictive Parser | Top-Down |
| 6 | Shift-Reduce Parser | Bottom-Up |
| 7 | Operator Precedence Parser | Bottom-Up |
| 8 | LR(0) Parser | Bottom-Up |
| 9 | SLR(1) Parser | Bottom-Up |
| 10 | CLR(1) Parser | Bottom-Up |
| 11 | LALR(1) Parser | Bottom-Up |

---
