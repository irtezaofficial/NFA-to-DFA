# Automata Project

A Python implementation of the classic automata theory pipeline:

**Regular Expression → NFA → DFA**

## Pipeline

1. **Regex → Postfix** (`regex_to_postfix.py`)  
   Inserts explicit concatenation operators and converts the infix regex to
   postfix notation using the
   [Shunting-yard algorithm](https://en.wikipedia.org/wiki/Shunting_yard_algorithm).

2. **Postfix → NFA** (`regex_to_nfa.py`)  
   Builds a Non-deterministic Finite Automaton from the postfix expression using
   [Thompson's construction](https://en.wikipedia.org/wiki/Thompson%27s_construction).

3. **NFA → DFA** (`nfa_to_dfa.py`)  
   Converts the NFA to a Deterministic Finite Automaton using the
   [Subset construction algorithm](https://en.wikipedia.org/wiki/Powerset_construction).

4. **Visualization** (`visual_utils.py`)  
   Renders both NFA and DFA diagrams as PNG images using
   [Graphviz](https://graphviz.org/).

## Supported Regex Operators

| Operator | Meaning     |
| -------- | ----------- |
| `*`      | Kleene star |
| `+`      | Union (OR)  |
| `( )`    | Grouping    |

> Concatenation is handled implicitly (e.g., `ab` means _a_ followed by _b_).

## Project Structure

```
automata_project/
├── consts.py              # Shared constants (e.g., epsilon symbol)
├── regex_to_postfix.py    # Regex → postfix conversion
├── regex_to_nfa.py        # Postfix → NFA (Thompson's construction)
├── nfa_to_dfa.py          # NFA → DFA (Subset construction)
├── visual_utils.py        # Graphviz-based automaton visualization
└── __init__.py
```

## Requirements

- Python 3.x
- [graphviz](https://pypi.org/project/graphviz/) Python package
- [Graphviz](https://graphviz.org/download/) binaries installed on your system

### Install Python dependencies

```bash
pip install graphviz
```

### Install Graphviz binaries

**Windows:** Download and install from
[graphviz.org/download](https://graphviz.org/download/). The default expected
path is `C:\Program Files\Graphviz\bin`.

**macOS:**

```bash
brew install graphviz
```

**Linux (Debian/Ubuntu):**

```bash
sudo apt-get install graphviz
```

## Usage

### Convert a regex to NFA and visualize

Run `regex_to_nfa.py` directly:

```bash
python regex_to_nfa.py
```

Enter a regular expression when prompted (e.g., `a(a+b)*b`). The NFA will be
printed to the console and displayed as a diagram.

### Convert an NFA to DFA and visualize

Run `nfa_to_dfa.py` directly:

```bash
python nfa_to_dfa.py
```

## Constants

Epsilon transitions are represented internally by the `$` symbol (defined in
`consts.py`) and rendered as `ε` in diagrams.
