# ECDSA-BSGS

ECDSA-BSGS is a Python project focused on implementing and studying the Baby-Step Giant-Step algorithm over elliptic-curve groups, in educational and experimental settings.

## Overview

This repository currently contains a small educational scaffold for elliptic-curve arithmetic and a toy Baby-Step Giant-Step demonstration on a small curve.

The project is intended for learning, testing, and code organization. It is not presented as a production-grade cryptographic recovery tool.

## Features

- Elliptic-curve point representation and point-at-infinity support
- Point addition, point negation, and scalar multiplication
- Toy Baby-Step Giant-Step demonstration on a small curve
- Basic unit tests with pytest
- Simple project layout for future refactoring and experimentation

## Installation

Clone the repository and create a virtual environment:

```bash
git clone git@github.com:darkpy77/ecdsa-bsgs.git
cd ecdsa-bsgs
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Usage

Run the educational demo:

```bash
python main.py
```

Run the test suite:

```bash
python -m pytest -q
```

## Project Structure

```text
ecdsa-bsgs/
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
├── src/
│   ├── __init__.py
│   ├── curve.py
│   └── toy_bsgs.py
└── tests/
    └── test_curve.py
```

## Status

This project is currently in an early educational prototype stage.

## Disclaimer

This repository is provided for educational, experimental, and research purposes only. Users are responsible for ensuring that any use of this code complies with applicable laws, regulations, and ethical standards.

## License

A license has not been added yet. Consider adding an open-source license such as MIT if public reuse is intended.
