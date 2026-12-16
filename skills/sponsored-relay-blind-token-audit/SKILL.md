# Sponsored Relay Blind Token Audit

Use for a fee sponsoring relay that co-signs user transactions, meters quota, issues blind tokens, or guards a treasury.

## Mechanism first
State actors, assets, state, conditions, consequence, and changed action before any candidate. Map issue, redeem, quota debit, co-sign, submit, refund, and expiry as one state machine. A relay that pays fees must never sign a transaction shape it did not fully validate.

## Hypotheses
1. Treasury drain: caller controls fee, priority fee, instruction list, account list, compute budget, or a second transfer while the relay only checks the first instruction.
2. Double spend: one token, receipt, entitlement, or quota unit redeems twice through spelling, encoding, case, whitespace, replay, race, retry, or cross endpoint reuse.
3. Unlinkability break: issuer key tagging, shared cookie jar, account identifier, timing, IP, receipt identifier, or deterministic nonce links purchase to spend.
4. Quota reset: reinstall, new account value, subscription value, device token, or entitlement replay mints a fresh allowance.
5. Receipt forgery: leaf only certificate checks, missing chain pinning, bundle or environment confusion, sandbox receipt on production, expired or revoked entitlement accepted.
6. Atomicity break: quota debited but transaction not submitted, transaction submitted but token not burned, partial failure refunded twice, or callback executes after the main transfer fails.

## Proof standard
Prefer source level and local reproduction when production calls cost real money or the program forbids production relay testing. Baseline valid flow, change one variable, show before and after quota, token, treasury, and transaction state. Error text alone is not a bug. Check published limitations, changelog, security page, and already reported list before claiming; known documented weakness is a duplicate. Never run automated scanning against a sponsored relay. Never include a recovery phrase or real user data in a report.
