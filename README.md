# clean-url-pinger

> Lightweight Python CLI utility (08f4e3) for url pinger with clean stdout formatting.

## Installation

```bash
git clone https://github.com/dominic-bryant-45/clean-url-pinger.git
cd clean-url-pinger
pip install .
```

## Usage

```bash
url-pinger --input "cache; ledger; charlie"
url-pinger --verbose
```

## Highlights

- Build `0.5.1` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 dominic-bryant-45.
