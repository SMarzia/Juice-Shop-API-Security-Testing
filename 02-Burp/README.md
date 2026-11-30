# Burp Suite Testing Artifacts

This folder contains selected HTTP request/response notes transcribed from the
Burp Suite screenshots supplied for the OWASP Juice Shop API Security Testing
project.

## Contents

- `Repeater-Requests/` — selected Repeater request/response records.
- `Notes/` — proxy workflow and interpretation notes.

## Scope

Target: `http://127.0.0.1:3000` (local OWASP Juice Shop lab)

Burp Suite Community Edition was used to inspect Postman traffic and replay
selected requests in Repeater.

## Important transcription note

These `.txt` files are clean documentation transcriptions, not native Burp
exports. Some values were not fully legible in the screenshots or were
intentionally redacted. Placeholders such as `<REDACTED_USER1_TOKEN>` are
deliberate and must not be treated as literal request values.

The screenshots remain the primary visual evidence in the project's
`04-Evidence/` folder. The request/response files summarize the visible
method, path, status, and relevant response behavior.

## Confirmed result

The cross-user basket test showed that User 1's valid bearer token could
retrieve basket ID 7 by changing the basket identifier, receiving HTTP 200.
The no-token request returned HTTP 401. This supports an IDOR/BOLA finding
caused by missing object-level ownership authorization.

## Findings not confirmed

The product-search input tests did not demonstrate SQL injection or XSS.
Do not describe those vulnerabilities as confirmed.

## Public repository hygiene

Authentication tokens, cookies, and passwords are redacted. Keep any original
unredacted captures private and do not commit them to a public repository.
