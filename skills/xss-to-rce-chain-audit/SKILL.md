---
name: xss-to-rce-chain-audit
description: Audit authorized web apps for stored XSS chains that reach credential minting, admin API access, unsafe archive extraction, and RCE.
---

# XSS to RCE Chain Audit

Use only on systems in written scope, own accounts, and local or test instances. Never exfiltrate real credentials or touch third party data.

## Chain model

Prove each link separately, then prove the handoff between links.

1. Entry. Low privilege user stores script in a profile, image path, record name, note, or rich text field. Identify source, storage, render context, escaping, sanitizer, and viewer role.
2. Viewer execution. Script runs in a privileged viewer session. Alert alone is entry proof, not impact.
3. Token reach. Check whether anti CSRF tokens are readable from DOM, page source, meta tags, or same origin responses the script can fetch.
4. Credential minting. Look for API key, token, webhook secret, invite, password reset, or session creation endpoints reachable by the viewer role without step up authentication, password confirmation, or recent auth check.
5. Privilege conversion. A minted credential must be tested only against own test accounts to show role, scope, expiry, revocation, and audit logging.
6. Server side sink. With admin API access, map package import, plugin install, template edit, file upload, archive extraction, job runner, and server script features.
7. Archive extraction. Check tar and zip handling for path traversal, absolute paths, symlink and hardlink escape, device files, permissions, and extraction outside the target directory. Test only in a disposable local instance with harmless marker files.
8. Adjacent parsers. Upload and import flows often parse XML, CSV, spreadsheets, and DTDs. Check XXE, entity expansion, and external entity resolution with local marker files only.

## Kill gates

- No privileged viewer, no chain.
- CSRF token unreadable and credential minting needs step up auth, chain stops at XSS.
- Minted credential is scoped, short lived, and cannot reach admin sinks, impact stays limited.
- Archive extraction rejects traversal and links, or runs in a sandbox with no write outside target, no RCE claim.
- Each weakness may be known or documented. Check advisories, CVE records, changelogs, and vendor docs before claiming novelty.
- Vendor has no bounty or no safe harbour for the test, do not probe production.

## Evidence

Record baseline role, exact stored field, viewer role, token source, endpoint, step up check result, credential scope, sink reached, marker file path, before and after state, and cleanup. Redact secrets. Report the chain as one finding only when every handoff is proven, otherwise report links separately with honest severity.
