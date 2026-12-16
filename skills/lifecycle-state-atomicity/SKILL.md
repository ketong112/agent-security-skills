# Lifecycle State Atomicity

Use when a hunt touches callbacks, hooks, memo or forwarding instructions, verify then settle flows, partial registration, OTP state, collaborator revocation, signed URLs, export or download child endpoints, and any multi step state transition.

## Core invariant
Every effect must be bound to the exact authorization, principal, object, amount, asset, network, nonce, expiry, and parent state that approved it. If the primary action fails, every dependent effect must fail atomically. If access ends, every child path must recheck current parent authorization.

## Hunt map
1. Failed primary, live dependent. Transfer, deposit, mint, payment, or registration fails but callback, forward, approval, session, account, or entitlement persists. Prove with own accounts and before after state.
2. Verify settle gap. Recheck payee, asset, amount, network, nonce, expiry, balance, allowance, factory, target, and selector immediately before settlement. For ERC 6492, factory and factoryCalldata are attacker supplied calls executed by verifier or facilitator. Require allowlisted factory, validated calldata, atomic deploy plus transfer, and no persistent approval after failed transfer.
3. Revocation children. After collaborator, member, share, API key, or session revocation, replay old ids against page, widget, model, file, download, export, thumbnail, websocket, signed URL minting, and newly created signed URLs. Mutate resource after revoke to separate cache from live authorization.
4. Partial registration. Invalid field, failed OTP, abandoned signup, retry, email change, and social login linking must not create authenticated session or verified state. Test protected endpoint after each failed step in own account.
5. Source account confusion. A message naming a victim account must never make that account the source of funds or authority. Trace debit account, signer, payer, fee payer, and beneficiary separately.

## Kill rules
Cache delay documented and bounded, old signed URL until short expiry with no new minting, documented operator authority, and display only mismatch are not enough. Report only proven unauthorized state change, fund movement, persistent approval, or access after revocation.
