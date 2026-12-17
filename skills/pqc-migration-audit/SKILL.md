# Post Quantum Crypto Migration Audit

Use when a target claims post quantum readiness, ships hybrid key exchange, or a hunt touches RSA, ECC, Diffie Hellman, TLS, SSH, messaging ratchets, code signing, or long lived encrypted archives.

## Threat split
Shor breaks RSA, ECC, and finite field Diffie Hellman once a cryptographically relevant quantum computer exists. Grover only weakens symmetric crypto and hashes, so AES 256 and SHA 384 or stronger stay usable. Do not report AES or hash use as quantum broken.

Harvest now decrypt later makes key exchange urgent before signatures. Recorded traffic and stored ciphertext with long lived secrets can be decrypted later, so key establishment migrates first. Signature forgery only matters once the quantum machine exists, except long lived roots, firmware, archives, and timestamps that must verify decades later.

## Standards map
ML KEM, FIPS 203, lattice, key encapsulation, the default key exchange replacement. ML DSA, FIPS 204, lattice signatures. SLH DSA, FIPS 205, hash based signatures, conservative backup with large signatures. FN DSA, FIPS 206, Falcon based compact signatures, still in development at last check, verify live before citing status. HQC, code based backup KEM selected March 2025, standard still pending at last check, verify live. Different math families spread risk, one family break must not sink the whole system.

NIST transition dates at last check, RSA and ECC deprecated after 2030 and disallowed after 2035 under NIST standards, federal migration target 2035. Verify live before using any date in a report, dates move and drafts differ from finals.

## Audit checks
Inventory every public key use, key exchange, signatures, certificates, pinned keys, stored ciphertext, backups, and protocol negotiation. Classify secret lifetime, recorded traffic exposure, and who can force a fallback.

Hybrid key exchange, classical plus ML KEM, is only as strong as the combiner and negotiation. Test downgrade stripping, unknown group handling, transcript binding, combiner that ignores one shared secret, reuse of KEM ciphertext or ephemeral key, and fallback to classical only on error. A hybrid label with silent classical fallback is the finding, not the label.

Check parameter set, ML KEM 768 is the common default, key and ciphertext sizes against MTU, fragmentation, handshake timeouts, and middlebox breakage that pushes operators to disable it. Check constant time decapsulation, implicit rejection on bad ciphertext, RNG quality, and side channel notes for the exact library version.

Signatures, check verification accepts both classical and post quantum where policy requires both, algorithm confusion between ML DSA and SLH DSA encodings, oversized signature truncation, and root or firmware keys with no rotation path. Crypto agility is the deliverable, algorithm identifiers versioned, keys rotatable, negotiation authenticated.

## Kill gate
Mere RSA or ECC use today is not a bug bounty finding. Kill unless the program scope, a published migration commitment, a compliance deadline, long lived secret exposure, or a concrete downgrade, combiner, fallback, or negotiation flaw makes it a present defect. Claim of post quantum protection that silently falls back, or marketing that contradicts the negotiated group actually observed, is provable. Prove with the negotiated group and transcript from own accounts or own server, never by harvesting third party traffic.
