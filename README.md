# 🧠 Knights & Knaves Logic Solver

![Python](https://img.shields.io/badge/Python-3.11-blue)
![CS50 AI](https://img.shields.io/badge/CS50-AI_Project-orange)
![Logic](https://img.shields.io/badge/Logic--Reasoner%20AI-✓-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

A compact but powerful **propositional-logic inference engine** that solves *Knights and Knaves* puzzles by exhaustively evaluating all possible truth assignments.  

This project demonstrates clean object-oriented design, symbolic logic representation, model checking, and AI reasoning — all in fewer than 300 lines of Python.

---

## 📁 Project Structure

```
.
├── logic.py   # Core logic engine (symbols, connectives, model checking)
└── puzzle.py  # Knights & Knaves puzzle definitions using the logic engine
```

---

## 🧠 Overview

This project implements a **mini theorem prover** capable of determining whether a set of logical statements (the *knowledge base*) entails a particular conclusion.

It does so by:

1. Representing logical expressions as Python classes (`Symbol`, `And`, `Or`, `Not`, etc.).
2. Building a complete model of all possible truth assignments.
3. Evaluating the truth of the knowledge base under each model.
4. Confirming whether the query is true whenever the knowledge base is true.

The system follows the traditional CS50 AI approach but is heavily reorganized and documented for **clarity, readability, and future extensibility** — something recruiters appreciate in portfolio projects.

---

## 🧩 How the AI Works

### 1. **Symbolic Logic Representation**

Each statement is encoded as a symbolic logical expression:

```python
A = Symbol("A is a Knight")
B = Symbol("B is a Knave")

sentence = And(A, Not(B))
```

The engine supports:

- `And`
- `Or`
- `Not`
- `Implication`
- `Biconditional`

All of them evaluate recursively on a truth model.

---

### 2. **Model Checking via Exhaustive Search**

The function:

```python
model_check(knowledge, query)
```

…generates **every possible truth assignment** for the symbols involved, and checks:

```
If knowledge is TRUE ➜ query must also be TRUE
```

If this holds for *all* models, the query is logically entailed.

---

### 3. **Example: Puzzle 0**

A says:  
> *"I am both a knight and a knave."*

Encoding:

```python
knowledge0 = And(
    # A can be only one
    Or(
        And(AKnight, Not(AKnave)),
        And(AKnave, Not(AKnight))
    ),

    # If A is a Knight, his statement is true
    Implication(AKnight, And(AKnight, AKnave)),

    # If A is a Knave, his statement is false
    Implication(AKnave, Not(And(AKnight, AKnave)))
)
```

**Conclusion:**  
The engine discovers that A cannot be telling the truth → A is a **Knave**.

---

### 4. **ASCII Diagram (Inference Pipeline)**

```
┌──────────────┐
│ Knowledge KB │
└──────┬───────┘
       │ symbols()
       ▼
┌────────────────────────┐
│ Generate all truth      │
│ assignments (models)    │
└─────────┬──────────────┘
          │ evaluate()
          ▼
┌────────────────────────┐
│ Check KB ⇒ Query holds │
│ for every valid model  │
└────────────────────────┘
```

---

## ▶️ Running the Project

### **1. Clone the repository**
```bash
git clone <your-repo-url>
cd knights-and-knaves
```

### **2. Run puzzles**
```bash
python puzzle.py
```

You will see which characters must be knights or knaves based on logical deduction.

---

## 📘 Concepts Covered

This project demonstrates:

- ✔️ **Symbolic logic representation**
- ✔️ **Model checking**
- ✔️ **Truth-table reasoning**
- ✔️ **OOP design patterns**
- ✔️ **Recursion**
- ✔️ **Exhaustive search**
- ✔️ **Knowledge representation (KR)**
- ✔️ **Readable, maintainable code with rich comments**

### Bonus Recruiter-Friendly Notes

- The code is intentionally verbose with comments to capture the reasoning behind design choices.
- This makes it ideal for demonstrating **thought process**, not just implementation.
- The logic engine can be reused in:  
  → constraint solvers,  
  → small expert systems,  
  → automated reasoning tasks,  
  → educational tools.

---

## 📄 License

This project is open-source and available under the **MIT License**.
