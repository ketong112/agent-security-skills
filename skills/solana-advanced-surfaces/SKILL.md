# Solana Advanced Surfaces Security

Use for Solana hunts touching Token 2022 extensions, Light Protocol ZK compression, MagicBlock Ephemeral Rollups, ordering and scheduler assumptions, and consensus adjacent claims. Read official docs live before verdict because versions move.

## Gate
State mechanism, actors, state, conditions, consequence, changed action. Scope and duplicate check first. Local validator, devnet, or own accounts only unless program explicitly allows more. Display state is not proof, decode account bytes and prove state transition.

## Token 2022
Mint and account extensions live in TLV after base layout and most mint choices are fixed at creation. Enumerate every extension and authority before judging safety. High value checks are transfer hook extra account metas and hook program authority, permanent delegate, transfer fee withheld and harvest paths, default frozen state, non transferable bypass through burn mint or delegate, metadata pointer substitution, interest bearing display versus raw amount, confidential transfer proof binding to mint account amount and auditor, CPI guard, group and member pointers. Integration bugs often come from assuming classic SPL behavior, wrong program id, missing extra accounts, fee net versus gross, or hook side effects not atomic with expected business state.

## Light ZK compression
Compressed account identity is hash in state tree, optional address is persistent id, validity proof binds current state to onchain root, write nullifies old leaf and appends new hash. Check proof reuse across tree, root, owner, address, lamports, data hash, batch position, prove by index version differences, indexer supplied state trusted without proof, address uniqueness proof, decompress and compress round trip, rent and lamport sum checks, and stale root acceptance window. Indexer is availability and proof source, not authority.

## MagicBlock Ephemeral Rollups
Delegation changes account owner to Delegation Program and names ER validator. ER clones delegated account, executes, commits only when program schedules commit, undelegation commits and restores owner through callback. Check who can delegate, commit, undelegate, choose validator, trigger callback, replay commit, commit stale state over newer base state, split dependent accounts across commits, fee payer and vault substitution, session expiry, router routing to wrong layer, and base layer reads while delegated. Atomic commit list matters for dependent accounts.

## Ordering and consensus
Alpenglow, Agave scheduler, Firedancer tiles, Jito BAM, leader schedule, and priority fees affect ordering, inclusion, and timing, not authorization. Treat MEV, sandwich, liquidation race, and oracle staleness as mechanism questions with measured profit and program rules. Do not call ordering a bug without invariant break beyond accepted market ordering.

## Proof standard
Fork or local validator with real program ids and account layouts where possible. Show before state, instruction, after state, authority used, and why an external attacker can repeat it. Kill documented authority powers, issuer rug powers disclosed by extension, indexer downtime, and client display mismatch without state loss.
