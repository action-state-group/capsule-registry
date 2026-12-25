# AGENTS.md

How to check and change this repository, the capsule-registry semantics
registry ([`REGISTRY.md`](REGISTRY.md)) and its interim policy
([`REGISTRATION-POLICY.md`](REGISTRATION-POLICY.md)), for coding agents and new
contributors. The DCO, how an entry is proposed and the scope rules are in
[CONTRIBUTING.md](CONTRIBUTING.md); read it before your first change.
Vulnerabilities go to [SECURITY.md](SECURITY.md).

## Prerequisites

- `python3`, for `scripts/check.sh`.

## Before every push

Run `scripts/check.sh`. It runs what CI runs on pull requests and main;
CONTRIBUTING.md, "Before every push", names the steps it does not run.

## Rules

- Sign off every commit (`git commit -s`).
- This repository is public. The neutrality check scans every pull request
  against a term list held in a repository secret; never add that list here.
  leak-lint (`.github/leak_lint.py`) refuses internal ids, paths and
  coordination vocabulary in the committed tree.
- Semantics only. Algorithms, digest contexts and canonicalization profiles
  belong to scitt-payload-binding; cite its entry, never restate it
  (CONTRIBUTING.md, "Scope discipline").
- One entry, one ruling. A pull request that proposes several entries gets a
  separate promotion ruling for each (REGISTRATION-POLICY.md, "Entry
  lifecycle").
- A promoted entry never changes meaning. A changed convention is a new entry.
