# Formal Verification Lean Audit

Use for Lean proofs, formal verification claims, invariant based logic bug hunting, proof bounties, and audited formally verified protocols.

## Method
Write mechanism, actors, state, conditions, consequence, changed action. Extract invariants from docs and code, then try to falsify each invariant before proving it. A proof is only as strong as specification, model boundary, compiler, deployment, external oracle, and assumptions.
For Lean, check theorem statement exactness, axioms, sorry, native decide, unsafe definitions, model versus deployed bytecode or program, integer bounds, rounding, conservation, authorization, and liveness. Rebuild and kernel check in clean environment. For logic bugs, informal correctness proof first, then concrete counterexample input and runnable PoC.
Kill proof of weaker statement, model only result presented as deployed safety, trusted operator assumption hidden in invariant, and benchmark style claim without reproducible input.
