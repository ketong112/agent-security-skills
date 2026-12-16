---
name: neo-n3-node-security
description: Audit Neo N3 CSharp node, NeoVM, dBFT, P2P, serialization, RPC, plugins, and DevPack with local-only PoC and duplicate gates.
---

# Neo N3 Node Security

Use only inside an authorized program scope. For Neo bounty, test only an isolated local network. Never test MainNet or public TestNet.

## Mechanism map

Neo N3 uses dBFT. NEO holders elect a 21 member Council and the top seven become consensus nodes. A block needs agreement from more than two thirds. GAS pays system and network fees and is minted per block under Council parameters. Transactions carry scripts and witnesses. NeoVM executes scripts and interop services. Native contracts hold policy, oracle, role, token, and contract state. P2P peers exchange headers, blocks, transactions, consensus payloads, and inventory. RPC and plugins expose node functions, but optional plugin issues may be downgraded unless default configuration is affected.

## Pin before probing

Record release tag, commit for every repository, hard fork heights, configuration, network magic, validator set, and whether the path is default. Measure repository and build size before downloading or building. Stop on an execution risk notice and request fresh approval for that exact notice.

## Hypotheses

1. Consensus and P2P validation. Check view, height, speaker, validator index, signatures, duplicate payloads, recovery messages, block and transaction relay limits, peer scoring, and state transitions. A valid proof changes safety or liveness with no more than the tolerated Byzantine count, or crashes an honest local node from one peer message.
2. Serialization and parser differentials. Check every length, count, nested depth, enum, hash, address, script, witness, manifest, NEF, block, transaction, and consensus payload boundary across validator, parser, signer, storage, RPC, and relay. Correct length with wrong charset or curve must not pass one path and fail another in a security relevant way.
3. NeoVM and interop pricing. Check stack, reference counting, iterator, storage find, deserialize, crypto verify, contract call, oracle, and native contract paths for repeated work charged once, unbounded recursion, memory growth, or state change after fault. Measure CPU, memory, GAS charged, and block time against a clean control.
4. RPC and plugin authorization. Check default exposure, wallet and state changing methods, session and iterator lifetime, batch limits, JSON parser differentials, and plugin loading. Optional plugin findings need default impact to rise above low.
5. DevPack compiler and manifest generation. Check generated NEF, manifest permissions, wildcard calls, storage flags, payable flags, ABI types, and source to bytecode mismatch. A compiler bug needs a deployed local contract consequence, not only odd output.

## Method

Read scope and ineligible rules first. Map surfaces and write at least three hypotheses from different classes. Search duplicates by function name and mechanism across GitHub, audits, papers, release notes, and public writeups. Known dBFT paper attacks and patched witness or iterator issues are duplicates unless a new root cause is proven.

Use public tools first. For dotnet fuzzing, prefer a narrow harness around real deserializers and VM entry points, with documented invalid input exceptions treated as expected and every other exception triaged. Property tests should assert round trip, bounded allocation, deterministic rejection, and no state change on fault. SharpFuzz and libFuzzer are options only after tool provenance, version pinning, and local isolation are checked.

PoC must run the real pinned code in an isolated local Neo network. Mock contracts or local reimplementations are not proof. Show clean control, malicious input, measured impact, and why fees or limits do not contain it. Keep secrets and private keys out of logs and reports.

## Closure

Coverage table must cover consensus, P2P, serialization, NeoVM interop, native contracts, RPC plugins, DevPack, and build or dependency surface. Mark each tested clean, candidate, blocked with exact blocker, or not relevant with reason. Zero candidates is not progress. Do not submit without explicit approval of exact report content.
