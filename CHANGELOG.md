# Changelog

## 1.0.0 (2026-11-30)

First stable release. Check whether a device has the evidence it needs at each stage of its life, from request to secure retirement.

### What's in 1.0
- A lifecycle check that reports gaps stage by stage, and a CLI that exits non-zero on any gap so it can sit in a pipeline.
- A policy engine where you define stages, controls and severities. Missing evidence is reported separately from failed evidence, and neither can pass quietly.
- Two hands-on labs: clinical workstation sign-in performance, and a Teams Calling cutover tabletop.

### Run it
```bash
python cli.py examples/sample_evidence.json
python -m unittest discover -s tests -v
```
Python 3.11 or newer, no third-party packages.

### Limits
Vendor-neutral and educational. The controls are examples, and all evidence and scenarios are fictional.
