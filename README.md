# Compiler Design Parsers in Python

A comprehensive, standalone collection of **Top-Down** and **Bottom-Up** syntax analysis algorithms implemented in Python. Designed for Google Colab and local Python environments, each module includes theoretical explanations, automated parsing table generation, canonical item set construction, and step-by-step stack execution traces.

---

## Implemented Algorithms

### 1. Top-Down Parsing
* **FIRST and FOLLOW Sets:** Recursively computes `FIRST` and `FOLLOW` sets for context-free grammars (including $\epsilon$-productions).
* **LL(1) Predictive Parser:** Constructs the $M[A, a]$ predictive parsing table and traces leftmost derivations on input strings.

### 2. Bottom-Up Parsing
* **Operator Precedence Parser:** Uses terminal precedence relations ($\lessdot, \doteq, \gtrdot$) to shift and reduce arithmetic expressions.
* **LR(0) Parser:** Builds the canonical collection of LR(0) items (`CLOSURE` and `GOTO`) and constructs zero-lookahead parsing tables.
* **SLR(1) Parser (Simple LR):** Resolves LR(0) conflicts by restricting reductions to terminals in `FOLLOW(A)`.
* **CLR(1) Parser (Canonical LR):** Builds LR(1) item sets with 1-token lookaheads $[A \to \alpha \cdot \beta, a]$ for full deterministic context-free grammar coverage.
* **LALR(1) Parser (Look-Ahead LR):** Merges CLR(1) states sharing identical LR(0) cores to minimize table size while preserving lookahead precision.

---

## Comparison Overview

| Parser | Direction | Lookahead | Table Reduction Rule | State Count |
| :--- | :--- | :--- | :--- | :--- |
| **LL(1)** | Top-Down | 1 token | `FIRST(α)` & `FOLLOW(A)` | — |
| **Operator Precedence** | Bottom-Up | 1 token | Precedence relations (`<`, `=`, `>`) | — |
| **LR(0)** | Bottom-Up | 0 tokens | All terminals | Minimal |
| **SLR(1)** | Bottom-Up | 1 token | `FOLLOW(A)` | Minimal |
| **CLR(1)** | Bottom-Up | 1 token | Exact item lookahead $a$ | Largest |
| **LALR(1)** | Bottom-Up | 1 token | Merged item lookaheads | Minimal |

---
