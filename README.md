# Zero Trust Maturity Matrix

[![CI](https://github.com/GarciaVillenaLuis/zero-trust-posture-matrix/actions/workflows/ci.yml/badge.svg)](https://github.com/GarciaVillenaLuis/zero-trust-posture-matrix/actions/workflows/ci.yml) [![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

> NIST SP 800-207 and CISA ZTMM, turned into a questionnaire you can actually score.

A maturity-assessment tool for Zero Trust programmes: five pillars (identity,
devices, networks, applications, data) scored from a structured questionnaire,
mapped to NIST SP 800-207 principles and the CISA Zero Trust Maturity Model.
Useful in GRC workshops to make "where are we?" a number with a paper trail
instead of an opinion.

## Quick start

```bash
git clone https://github.com/GarciaVillenaLuis/zero-trust-posture-matrix.git
cd zero-trust-posture-matrix
python3 zero_trust_eval.py --input-file samples/enterprise_assessment.json --format table
python3 zero_trust_eval.py --format markdown
```

## How it works

- `zero_trust_eval.py` — scores the assessment JSON, reports per-pillar
  maturity and exports table/JSON/Markdown for governance reporting.
- `matrix/` holds the maturity model data; `samples/` an example assessment.

## Limitations — read before relying on it

- A scored questionnaire, **not continuous verification**: it measures what
  you declare in the assessment, not what your environment enforces today.
- Sample scores in the example file are illustrative input, not a measurement
  of any real organisation.

## Author

**Luis García Villena** — Security Transformation Analyst at Accenture, focused on
cybersecurity GRC and transformation (ISO 27001, NIST CSF 2.0, DORA, IAM,
third-party risk and cloud security). [LinkedIn](https://www.linkedin.com/in/luis-garcia-villena/)

Personal project, built and maintained outside work. No client or employer material.
Licensed under the [Apache License 2.0](LICENSE).
