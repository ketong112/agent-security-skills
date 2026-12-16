# Smart Contract Audit Readiness

Use before a Solidity or Rust Solana audit, bounty submission, or grant review to judge whether a codebase is ready for deep security work. Readiness is not vulnerability proof and never replaces audit or PoC.

## Scope freeze
Record repo, commit, in scope contracts or programs, out of scope, deployed addresses, compiler or toolchain versions, dependencies, upgrade authority, privileged roles, trust assumptions, known issues, and previous audits. Missing scope or moving code is a blocker.

## Solidity checks
Build from clean checkout, tests pass, branch coverage measured, invariant and fork tests present, assertions meaningful, NatSpec on custom external functions, pragma locked, no console or TODO in production paths, dependency versions pinned, deployment scripts deterministic, verification data ready, SECURITY.md states trust model. Static analysis output is triaged, not pasted as findings.

## Rust Solana checks
Build and test from clean checkout, Anchor or native constraints explicit, signer owner mint PDA seed and account closure checks present, Token 2022 extensions enumerated, CPI programs pinned, rent and lamport accounting tested, upgrade authority documented, IDL matches program, devnet or local validator proof separated from mainnet claims.

## Scoring
Score coverage, test quality, documentation, hygiene, dependencies, deployment, and context separately. Every fail needs file location and concrete fix. Quick wins first. A high readiness score with untested privileged paths is still not ready.

## Hunter use
For bounty targets, readiness gaps point to likely weak surfaces, thin tests, undocumented trust, stale dependencies, and deployment mismatch. Convert each gap to a hypothesis, then prove payload or state consequence under ai-candidate-kill-gate before naming a bug.
