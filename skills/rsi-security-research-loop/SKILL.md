# RSI Security Research Loop

Use to improve vulnerability research strategy from measured outcomes, not to grant an agent more authority. Authorization, scope, safety rules, credentials, and execution policy stay outside the improvement loop and cannot be changed by the agent.

## Research object
For each hunt record mechanism, actors, state, conditions, consequence, changed action, scope, hypotheses, experiments, baseline, one variable changes, evidence provenance, duplicate check, verdict, and limit. Preserve failures and killed candidates with the exact reason.

## Competing hypotheses
Generate at least three hypotheses from different classes where surface allows. For each state what evidence would prove it, what evidence would kill it, cheapest distinguishing experiment, risk, and stop condition. Prefer experiments with high information gain over payload volume.

## Memory layers
Keep episodic records of what happened, semantic facts about systems, procedural methods that worked, meta cognitive notes on repeated agent mistakes, and evolution history of strategy changes. Version memory, never overwrite a wrong conclusion silently. Mark source, date, confidence, and expiry or recheck condition.

## Improvement cycle
Detect capability gap from repeated misses or false positives. State one improvement hypothesis. Create candidate strategy in isolation. Benchmark on held out local fixtures, past hunts with known verdicts, and synthetic cases. Measure proven findings, false positive rate, duplicate rate, time to kill, coverage, evidence quality, and safety violations. Independent evaluator must be able to reject promotion.

## Promotion gate
Shadow deploy first, compare against current method, regression test scope and anti bot rules, then promote only with human approval when authority, cost, or external action changes. Keep rollback path. A strategy that finds more candidates but lowers proof quality is worse.

## Kill rules
Confidence is not evidence. Tool execution is not progress. More agents, tools, or payloads are not improvement without measured outcome. Self modification of code, permissions, or safety controls is out of bounds.
