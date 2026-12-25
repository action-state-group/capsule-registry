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
- This repository is public. The neutrality check scans pull requests from
  branches of this repository against a term list held in a repository
  secret; never add that list here. A pull request from a fork is not
  scanned: `neutrality.yml` fails before the scan, because the secret is not
  available to it, and a maintainer re-homes the change to a branch of this
  repository after reading the diff.
  leak-lint (`.github/leak_lint.py`) refuses internal ids, paths and
  coordination vocabulary in the committed tree.
- Semantics only. Cite, never restate, mechanical content from its owner:
  canonicalization algorithms and tokens from scitt-payload-binding's
  Canonicalization Algorithm Registry; artifact-type and digest-context
  declarations from the profile that owns them under CPB-04, not from
  scitt-payload-binding (README.md, "Two registry homes";
  REGISTRATION-POLICY.md, "Scope").
- One entry, one ruling. A pull request that proposes several entries gets a
  separate promotion ruling for each (REGISTRATION-POLICY.md, "Entry
  lifecycle").
- A promoted entry never changes meaning. A changed convention is a new entry.
