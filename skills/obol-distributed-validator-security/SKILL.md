# Obol Distributed Validator Security

Use for Obol Charon, DKG, DV Launchpad, public API, relay, OVM, OBOL token, and legacy Splits hunts.

## Mechanism
A distributed validator is one Ethereum validator operated by a BFT cluster. Operators hold BLS key shares, sign partial duties, and aggregate threshold signatures without reconstructing the full validator key in normal operation. Charon sits between validator client and beacon node, coordinates duties through QBFT consensus and libp2p, and uses cluster definition and lock hashes to bind operator set, threshold, withdrawal credentials, fee recipient, and validator public keys. DKG creates shares. Launchpad and API coordinate definitions, invites, operator signatures, locks, and pre signed exits. OVM holds withdrawal authority and splits principal and rewards by roles.

## Actor priority
External attacker first. Cluster member insider second. Relay or peer position is constrained and usually lower. Operator opting into unsafe flags or approving a shown definition is not a finding by itself.

## Scope gates
Read official bounty page live before probing. Charon and contracts only local fork, local devnet, tagged release tests, or Foundry fork. Launchpad and API only Hoodi with own wallets, identities, and clusters, low manual traffic. Never mainnet or public testnet code except Hoodi Launchpad exception. Never automated heavy traffic, DoS, third party data, social engineering, or disclosure before patch.

## Hypotheses
1. External peer or relay input causes slashable signature, key share leak, ENR key leak, remote code execution, or indefinite partition. Test parser bounds, signature domain separation, duty and slot binding, replay across cluster, epoch, fork, and validator index.
2. DKG or cluster lock substitution survives careful review. Test definition hash, lock hash, operator ENR binding, threshold, withdrawal credentials, fee recipient, version downgrade, and signature verification on every field that changes trust.
3. Launchpad or API authorization lets one own account mutate another own account cluster, invite, exit, or withdrawal state. Use two own Hoodi identities only. Stop on third party data.
4. OVM role bitmap, exit, consolidation, deposit, split, upgrade, or accounting logic redirects or freezes funds. Use Foundry fork with deployed bytecode verified against source.
5. Token governance, delegation, mint, burn, transfer, or vote accounting breaks supply or control. Use fork proof.
6. Resource exhaustion from external position only. Peer or relay required exhaustion is known lower class, check duplicates before spending time.

## Known duplicate classes
Legacy lock before v1.10.0 missing signatures. Fee recipient warn only. Peer or relay resource exhaustion. Operator signature trust model. Split address prediction. Read Charon, SDK, Splits, API and Launchpad known issues before drafting.

## Proof standard
Go test or patch against tagged Charon release, local devnet script, Foundry fork test, or exact Hoodi requests with own accounts. State closest known issue and difference. Measure slash, key reconstruction threshold, fund movement, exit forced, liveness duration, or exact unauthorized state change. Error, panic in own node, display issue, or scanner output alone is not a candidate.

## Stop conditions
Anti bot once, rate limit, lock, third party data, mainnet requirement, private key request, flag signal, or unclear scope. Stop and report.
