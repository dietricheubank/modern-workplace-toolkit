# Modern Workplace Toolkit

[![Python tests](https://github.com/dietricheubank/modern-workplace-toolkit/actions/workflows/test.yml/badge.svg)](https://github.com/dietricheubank/modern-workplace-toolkit/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Check whether a device has the evidence it needs at each stage of its life, from request to secure retirement, plus two hands-on labs for endpoint and voice teams.

**The decision it supports:** is this device ready to move to the next stage, or do we have a gap? The trap in most checklists is that a missing record reads the same as a pass. Here, evidence that was never recorded is reported as **missing**, separately from evidence that **failed**, and each control carries a severity so the high-risk gaps come first.

## Quick start

Python 3.11 or newer. No third-party packages.

```bash
git clone https://github.com/dietricheubank/modern-workplace-toolkit.git
cd modern-workplace-toolkit
python cli.py examples/sample_evidence.json
python -m unittest discover -s tests -v
```

For a device that only has its request approved, the lifecycle check shows where the gaps are:

```text
$ python app.py
request: PASS
provision: GAPS asset_tag, enrollment_verified
secure: GAPS encryption, patch_policy
operate: GAPS monitoring, support_owner
retire: GAPS data_wipe_evidence, inventory_updated
```

`cli.py` runs the same check on a JSON evidence file and exits non-zero if any stage has a gap, so it can sit in a pipeline.

## The policy engine: missing is not a pass

[`policies.py`](policies.py) takes your own stages, controls and severities:

```python
from policies import evaluate_policy, summary

policy = {"secure": {"encryption": "high", "patch_policy": "high"},
          "retire": {"data_wipe_evidence": "high"}}
evidence = {"secure": {"encryption": True, "patch_policy": False}}

summary(evaluate_policy(policy, evidence))
# {'total': 3, 'passed': 1, 'high_priority_gaps': ['secure.patch_policy', 'retire.data_wipe_evidence']}
```

The patch policy **failed**; the wipe evidence is **missing**. Both are high-priority gaps, and neither can quietly pass. The [policy tests](tests/test_policies.py) pin that behaviour down.

## Labs

- **[Clinical Workstation Performance Lab](labs/clinical-workstation-performance/)**: time sign-in, desktop visibility and first-task readiness on a test workstation, with medians and worst cases per station type.
- **[Teams Calling Cutover Lab](labs/teams-calling-cutover/)**: a 20-minute tabletop where a voice lead, a test caller and the service desk decide whether the next migration wave can go after an inbound calling failure.

The [endpoint lifecycle workflow](docs/endpoint-lifecycle.md) shows the stages and where evidence gaps are recorded.

## Limits

Vendor-neutral and educational. The controls are examples; a real baseline comes from your organization's approved policies, device classes and security and records obligations. All evidence and scenarios are fictional.

## How I built this

The stages, the labs and the missing-is-not-a-pass rule come from leading endpoint and voice services. I set the rules and decide what goes in; I use AI assistants, including Claude, to draft code, tests and documentation. The test suite runs on every push and pull request.

## License

[MIT](LICENSE)
