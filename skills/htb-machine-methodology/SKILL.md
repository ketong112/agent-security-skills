# HTB Machine Methodology

Use only for authorized Hack The Box machines, CTF labs, and explicitly scoped pentest targets. Source reference DsokeyyV/htb-methodology, MIT, audited read only 16 Dec 2026. Do not run its setup scripts without fresh audit and user approval.

## Flow
Record target, scope, time, credentials table, services, hypotheses, and evidence. Enumerate ports, versions, web routes, virtual hosts, shares, users, and service specific surfaces before exploitation. Keep one variable per probe and preserve exact commands and output.

## Web and services
Map authentication, authorization, upload, template, database, file read, command execution, deserialization, SSRF, and second order flows. For each service identify version, anonymous access, default or reused credentials only where lab rules allow, writable paths, and trust boundary. A banner or error is not foothold proof.

## Foothold and privilege
Stabilize shell, identify user, groups, sudo or token privileges, writable services, scheduled tasks, cron, PATH, capabilities, kernel, credentials in configs, and internal ports. Prefer least noisy proof and avoid destructive changes. Credential reuse is tested only inside authorized lab scope.

## Active Directory
Sync time, map domain, users, groups, ACLs, Kerberos roastable accounts, delegation, AD CS templates, LAPS, gMSA, SYSVOL, trusts, and replication rights. Separate enumeration, credential access, lateral movement, and domain dominance evidence. Documented admin power is not a vulnerability by itself.

## Pivoting and reporting
Map internal routes before tunneling, bind only needed ports, and record pivot host and destination. Report root cause, exact preconditions, evidence, impact, remediation, and cleanup. Never copy flags or credentials into public notes.
