# Adversarial Exposure Validation

Use for authorized breach and attack simulation, OpenAEV style validation, and detection or prevention proof. Reference OpenAEV-Platform/openaev, Filigran, Apache 2.0 badge in README, audited from official repo metadata and README 16 Dec 2026. Do not install or run implants without explicit scope and approval.

## Gate
Written authorization, asset list, excluded systems, time window, payload class, data handling, rollback, and emergency stop are mandatory. Own lab or client scope only. A simulation finding is not a bug bounty bug unless program scope says so.

## Scenario design
Start from threat intelligence, intrusion set, campaign, CVE, and MITRE ATT&CK technique. Define expected prevention, expected detection, collector source, success condition, and failure condition before execution. One technique or one chain step per inject where possible. Record baseline control state.

## Execution
Use agent, implant, Caldera, or atomic test only on in scope endpoints. Prefer harmless markers, synthetic data, and reversible actions. Stop on unexpected production impact, third party data, anti bot or lock signals outside scope, or collector blindness that makes result unprovable.

## Scoring
Separate prevented, detected, got through, and inconclusive. Evidence needs timestamp, asset, technique, payload hash, control event, alert id, and raw log reference. No alert seen is not proof of no detection unless collector coverage and time sync are proven.

## Output
Report attack path, chokepoints, findings deduplicated across runs, remediation, retest result, and residual exposure. Write results back to threat intel coverage only with approval.
