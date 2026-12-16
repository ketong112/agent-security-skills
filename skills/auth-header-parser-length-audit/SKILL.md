# Auth Header Parser Length Audit

Audit pre-auth parsers of Authorization and similar credential headers in authorized scope or local source only.

## Mechanism to test
- Empty quoted username, colon immediately after opening quote, missing closing quote, quote after colon, embedded NUL, oversized username near 65535 and 65536.
- Length computed as end minus start without ordering check can underflow to -1, truncate to 0xffff, then index or NUL write far past buffer.
- Sibling branches, Basic, Digest, custom scheme, aws style, token, must share validation. One fixed branch does not prove siblings fixed.
- Reachability before authentication, default config, default port, alternate transport reaching same parser, database or service name only.
- Patch review, verify start precedes colon, distinct closing quote before colon, reject length above buffer bound before any write.

## Proof standard
- Local or authorized lab only. Baseline valid header, one malformed variable, crash or sanitizer trace, before after state.
- Error or crash alone is not RCE. Measured consequence and duplicate check required.
- Never probe third party production databases.
