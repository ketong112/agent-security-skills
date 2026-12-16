---
name: hunter-toolsmith
description: Build narrow private bug bounty tooling only after public tools fall short, with scope, account, rate, evidence, and duplicate gates.
---

# Hunter Toolsmith

Use when a bug bounty hypothesis needs repeatable checking, traffic analysis, request replay, or a custom parser that public tools do not cover well.

## Gate before building

1. Read the program scope, rules, severity table, ineligible list, and report channel.
2. State the mechanism, actors, state, conditions, consequence, and what result would prove impact.
3. Check existing public tools and installed skills first. Build only the missing narrow piece.
4. Use only accounts you own or are authorized to test, test data, local fixtures, testnet, or a live fork. Never use third party tokens or data.
5. Set target allowlist, request budget, rate limit, timeout, and stop conditions before running.

## Build pattern

1. Start with a local fixture or captured own account response.
2. Keep secrets outside code, logs, reports, and chat. Redact cookies, tokens, API keys, and personal data.
3. Make the checker deterministic. Record input class, expected secure result, actual result, status, and state change.
4. Separate discovery from proof. A scanner hit, status code, header, redirect, or public metadata is not a bug.
5. Prove impact with the smallest safe state change in the authorized account or a faithful live mirror.
6. Check duplicates across program disclosures, audits, GitHub, web, and papers for function name and mechanism.
7. Recheck scope before drafting. Report only proven impact with date, hour, steps, evidence, and remediation.

## Proxy and MCP use

1. Connect an assistant to Burp Suite or Caido only for targets already in scope.
2. Read traffic before replaying. Replay one request at a time with one changed variable.
3. Never replay payment, withdrawal, deletion, invitation, password reset, or other irreversible actions without explicit approval for that exact action.
4. Stop on anti bot failure, rate limit, account lock, unexpected third party data, or any system flag signal.
5. Close tabs and proxy sessions when done.

## Output

Return coverage, hypotheses tested, exact evidence, untested boundaries, duplicate result, and whether the candidate is submittable. Do not close clean from scanner output alone.
