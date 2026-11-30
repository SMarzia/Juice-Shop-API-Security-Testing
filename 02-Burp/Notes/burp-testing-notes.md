# Burp Suite Workflow Notes

1. Start the local OWASP Juice Shop instance at `http://127.0.0.1:3000`.
2. Start Burp Suite and confirm the Proxy listener is available at
   `127.0.0.1:8080`.
3. Configure Postman to use the Burp proxy.
4. Send a request from Postman and confirm it appears in Proxy HTTP history.
5. Send selected requests to Repeater for controlled replay and modification.
6. Record the request method, path, relevant headers, response status, and
   meaningful response fields.
7. Redact bearer tokens, cookies, and passwords before committing evidence.

## Evidence references

- AST-32: Burp successfully captured Postman traffic.
- AST-33: valid login in Repeater; HTTP 200.
- AST-34: invalid login; HTTP 401.
- AST-35: missing login credentials; HTTP 401.
- AST-36: basket request without Postman/bearer token context.
- AST-37: User 1's own basket (ID 6); HTTP 200.
- AST-38: User 1 token used to request basket ID 7; HTTP 200.
- AST-39: normal product search.
- AST-40: empty product-search query.
- AST-41: modified product-search input.

The screenshot numbering and filenames are preserved as supplied. These
notes do not claim that every header or response field has been reproduced.
