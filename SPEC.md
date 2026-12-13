# Spec

Goal: a seeded pipeline that replays identically across independent processes, checked by hashing every output.

## Commands

| step | command | what it proves |
|---|---|---|
| oracle | `python3 replay.py` | two independent runs match position by position |
| tests | `make test` | the steps in the Makefile test target pass; it prints `need: pip install pytest` and exits 1 when pytest is missing |
| mutants | `make mutants` | exit 1 if any mutant survives or if fewer than 3 are defined |
| regen | `make regen` | nothing is generated, a cold clone stays clean |
| check | `make check` | every tracked python file compiles and SPEC.md exists |

Limits: see the README.
