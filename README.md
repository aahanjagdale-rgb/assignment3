# Assignment 1 — DNA Fundamentals and Basic Tools (CCA3)

## Overview
This repository contains a professional, single-file Python module implementing DNA fundamentals (validation, counting, transcription,
reverse complement, basic statistics), plus tests and a demo. The code originated from the provided `Assignment3.py` and has been wrapped
into a safely importable module.

## Repository layout
Assignment1_DNA_Fundamentals/
├─ requirements.txt
├─ README.md
├─ .gitignore
├─ main.py
├─ src/
│ ├─ init.py
│ └─ dna_tools/
│ ├─ init.py
│ └─ dna_tools.py # Single-file module (all functionality)
└─ tests/
└─ test_dna_tools.py # Unit tests

bash
Copy code

## Running

1. (Optional) Create virtual environment and activate:

python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.\\.venv\\Scripts\\activate      # Windows (PowerShell/Command Prompt)
Install requirements:

bash
Copy code
pip install -r requirements.txt
Run the test-suite and demo (automatically):

Copy code
python main.py
Or run tests only:

bash
Copy code
python -m unittest discover -v
What the main.py does
Runs all unit tests (unittest discover) and prints results.

Runs a short demo using the module (statistics + profiling sample).

Notes on code quality:
Single-file module located at src/dna_tools/dna_tools.py.

Docstrings for functions and classes included (from original).

Uses Python standard library only (collections, unittest, random, time).

PEP8-style layout — you may run a linter to further conform to style rules.

Performance / Complexity comments:
Counting and scanning operations are O(n) time and O(1) extra space (alphabet-size).

str.translate and slicing are used for efficient complement and reverse operations.

Memory-friendly streaming generator for reverse complement included as example.
