# iOS XPC FileProvider Audit

Use for authorized Apple platform research, defensive review, and disclosure triage. Do not run public zero day PoC on user devices or third party devices.

## Mechanism
Privileged daemons often resolve bookmarks, file provider identifiers, security scoped URLs, and sandbox extensions for callers. Security depends on caller entitlement checks on every XPC method, integrity binding of provider domain item, path normalization inside provider root, inode resolution limits, and readonly versus writable wrapper creation.

## Audit checks
Enumerate XPC methods and compare sibling methods for missing access specifier or entitlement gate. Trace caller supplied bookmark data versus database lookup by workflow or object id. Verify HMAC or blob is checked on the exact path used, provider and domain cannot be swapped after integrity check, item traversal cannot leave provider tree, inode lookup cannot escape granted roots, symlinks and firmlinks are resolved before authorization, and wrapper permissions match caller rights. Test only on owned test device or simulator where program rules allow, with synthetic files.

## Disclosure
Record report date, vendor response, fix estimate changes, duplicate discoverers, and public release risk. Do not disclose exploit details before vendor patch unless user explicitly orders a disclosure decision after risk explanation. Public PoC existence is not a garapan by itself.
