# Signature Nonce RNG Audit

Use for ECDSA, Schnorr, EdDSA variants, hardware wallet signing, SDK randomness, deterministic nonce derivation, address reuse, and key recovery risk from biased nonces.

## Checks
Identify scheme, nonce generation, entropy source, domain separation, message hash, counter or session state, fault handling, and whether many signatures from one key are public. Bias, truncation, reuse, related nonce, low entropy, and predictable RNG can leak private key even when each signature looks valid.
Audit code and test vectors first. Never collect third party signatures to recover keys. Use own test keys and synthetic signatures. Count signatures per key only for own or public incident analysis. Patch does not erase old public signatures, so migration to fresh account may be required after signing flaw.
Kill documented deterministic scheme with audited derivation, single signature exposure without bias proof, and hardware RNG claims without code path.
