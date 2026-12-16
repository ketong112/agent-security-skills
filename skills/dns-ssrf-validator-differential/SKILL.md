# DNS SSRF Validator Differential

Use for SSRF validators, URL fetchers, webhooks, importers, resolvers, redirect handling, and DNS answer filtering. This is audit first. Never probe cloud metadata endpoints. Stop and report if a path points there.

## Core invariant
Every resolved address that the client may connect to must pass policy, and the client must connect only to a validated address with validated host, port, scheme, and redirect chain.

## Checks
Any match approval is the key flaw pattern. One public or loopback address must not approve a whole DNS answer containing private, link local, reserved, multicast, unspecified, IPv4 mapped IPv6, or alternate encoding addresses. Check all A and AAAA records, CNAME chains, rebinding between validation and connect, redirect to new host, URL parser differential, userinfo, fragment, backslash, unicode host, decimal octal hex IP forms, 0.0.0.0, IPv6 zone, and port confusion.
Pin resolved IP or revalidate at connect time. Preserve TLS SNI and Host correctly. Deny by default for non public ranges unless scope explicitly needs them. Test with controlled DNS or local fixtures and own endpoints only. A validator reading one record while client chooses another is proven by code path or controlled answer, never by touching metadata.
