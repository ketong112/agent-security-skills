# Recon to XSS Pipeline

Use only inside official bug bounty scope or authorized lab. Historical URL discovery is recon, not permission to probe every host.

## Pipeline
Collect URLs with gau or waybackurls for in scope domains only. Normalize and deduplicate with uro. Keep parameterized URLs, group by host path and parameter name, remove static assets, logout, delete, payment, and state changing endpoints. Replace one parameter at a time with a unique harmless marker first. Probe at low rate with httpx match regex for exact unencoded marker reflection, record status, content type, final URL, and response context.

## Proof gate
Reflection is not XSS. Classify context as HTML text, attribute, script, JSON, URL, or plain text. Encoded reflection is killed. Only after executable context is plausible, test a minimal payload in own browser session and prove script execution without harming other users. Stored XSS requires own account storage and victim context separation. DOM XSS requires source to sink trace.

## Safety
Filter scope before active probing, cap requests, stop on 429, anti bot, lock, third party data, or state change. Do not spray alert payloads across production URLs. A one line pipeline that ends in plain httpx only proves live URLs, not XSS.
