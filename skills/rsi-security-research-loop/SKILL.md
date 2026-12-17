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

## Invariant drivers
Drive hypotheses from security invariants the system must preserve, not from vulnerability class lists. Identity consistency, authorization consistency across interfaces and state transitions, tenant isolation, state consistency, data integrity, trust boundary integrity, protocol consistency between layers, temporal consistency for expiry revocation replay. For each invariant state the research question, where it could break, and the cheapest distinguishing experiment. Build a safe world model first, what is known, unknown, and assumed, before probing.

## Unknown problem discovery
Use differential behavior, metamorphic relations, state transition research, and edge or protocol intelligence to find problems outside known classes. Differentiation, deformation, and state transition probes must stay inside authorized scope and stop conditions. An unexplained behavior is a lead, not a finding, until reproduced with evidence.

## Evidence linked memory
Store claims with provenance, applicability, uncertainty, contradiction, and revision history, never as unqualified facts. Keep negative knowledge, what was tested and ruled out, and cross target transfer notes with the conditions that made a method work or fail. Evidence related claims must link to raw observation, not to model confidence.

## Evaluation laboratory
Judge capability growth on known, negative, difference, and held out scenarios, not on familiar benchmarks. A strategy that only improves on seen cases has not improved. Independent evaluation, shadow period, human approval, and rollback stay mandatory before promotion. RSI changes strategy only, never authorization, egress, sandbox, credentials, or safety controls.

## Kill rules
Confidence is not evidence. Tool execution is not progress. More agents, tools, or payloads are not improvement without measured outcome. Self modification of code, permissions, or safety controls is out of bounds.
