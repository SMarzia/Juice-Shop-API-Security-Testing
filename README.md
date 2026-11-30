# Web API Security Testing | Postman + Burp Suite

A hands-on API security testing project against a local OWASP Juice Shop instance using **Postman** and **Burp Suite Community Edition**. The project focuses on authentication, authorization, object-level access control (IDOR/BOLA), input handling, error behavior, and manual request interception/modification.

> **Lab scope:** All testing documented here was performed against a local OWASP Juice Shop lab at `http://127.0.0.1:3000`. This is a training project, not an assessment of a production application.

## Project Overview

| Item | Details |
|---|---|
| Target application | OWASP Juice Shop |
| Target URL | `http://127.0.0.1:3000` |
| API client | Postman |
| Interception and request replay | Burp Suite Community Edition |
| Testing approach | Manual API security testing |
| Main confirmed finding | Broken Object Level Authorization (BOLA/IDOR) in basket retrieval |

## Objectives

- Organize API requests in a Postman collection and local environment.
- Test login behavior with valid, invalid, and missing credentials.
- Extract and reuse the authentication token in subsequent requests.
- Review current-user and basket API behavior.
- Test whether a user can access another user's basket by changing the basket identifier.
- Test search input handling with normal, empty, apostrophe, script-shaped, random, and special-character values.
- Observe invalid endpoint and error responses.
- Intercept and replay selected Postman requests using Burp Suite Proxy and Repeater.
- Document test cases, evidence, findings, and remediation recommendations.

## Repository Structure

```text
Juice-Shop-API-Security-Testing/
├── 01-Postman/
│   ├── Juice-Shop-API-Collection.json
│   └── Juice-Shop-Local-Environment.json
├── 02-Burp/
│   ├── README.md
│   ├── Notes/
│   │   └── burp-testing-notes.md
│   └── Repeater-Requests/
│       ├── 01-login-valid.txt
│       ├── 02-login-invalid-credentials.txt
│       ├── 03-login-missing-credentials.txt
│       ├── 04-basket-user1-own-basket.txt
│       ├── 05-basket-user2-idor-test.txt
│       ├── 06-basket-without-authentication.txt
│       ├── 07-product-search-normal.txt
│       └── 08-product-search-empty-and-modified-input.txt
├── 03-Test-Cases/
│   ├── API-Test-Results.md
│   └── API-Test-At-a-Glance.md
├── 04-Evidence/
│   ├── AST-1 Project Structure.png
│   ├── AST-2 Postman 1.png
│   └── ... AST-41 evidence screenshots
├── 05-Reports/
│   └── API-Security-Assessment.md
├── .gitignore
└── README.md
```

The tree shows the recommended repository layout. The Burp Suite request/response text files are documentation transcriptions prepared from the supplied Burp screenshots; they are not native Burp project exports. Keep the original screenshots in `04-Evidence/` as the primary visual evidence. Add your actual exported Postman collection and environment files under `01-Postman/`.

## Lab Requirements

- Kali Linux or another supported desktop operating system.
- OWASP Juice Shop running locally.
- Postman Desktop application.
- Burp Suite Community Edition.
- A web browser.
- Two separate test accounts in the local Juice Shop instance.

## Lab Setup

### 1. Start OWASP Juice Shop

Start your local Juice Shop instance and confirm that it opens at:

```text
http://127.0.0.1:3000
```

Verify from a terminal:

```bash
curl -I http://127.0.0.1:3000
```

### 2. Configure Postman

Create a collection named:

`OWASP Juice Shop API Security Testing`

Create an environment named:

`Juice Shop Local`

Add these variables:

| Variable | Initial value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `token` | Empty |
| `basketId` | Empty |

Select the environment before sending requests.

### 3. Configure the login request

Create a request:

```http
POST {{baseUrl}}/rest/user/login
Content-Type: application/json
```

Use credentials for a test account created in your local Juice Shop lab:

```json
{
  "email": "YOUR_LAB_EMAIL",
  "password": "YOUR_LAB_PASSWORD"
}
```

Add this script under **Scripts → Post-response** to save the returned token and basket ID:

```javascript
const response = pm.response.json();

if (response.authentication && response.authentication.token) {
    pm.environment.set("token", response.authentication.token);
    pm.environment.set("basketId", String(response.authentication.bid));
}
```

Send the login request and verify that the `token` and `basketId` environment variables are populated. Do not commit real credentials or token values.

### 4. Configure Burp Suite

1. Open Burp Suite Community Edition.
2. Confirm a proxy listener is running on `127.0.0.1:8080`.
3. Configure Postman to use the local HTTP proxy at `127.0.0.1:8080`.
4. Send a request from Postman.
5. Verify that it appears in **Proxy → HTTP history**.
6. Use **Send to Repeater** to modify and replay selected requests.

## API Endpoints Tested

| Endpoint | Method | Testing purpose |
|---|---|---|
| `/rest/user/login` | POST | Authentication |
| `/rest/user/whoami` | GET | Current-user response |
| `/rest/basket/{basketId}` | GET | Basket access control |
| `/rest/products/search?q={query}` | GET | Search input handling |
| `/invalid-api-endpoint` | GET | Invalid route behavior |

## Testing Coverage

| Category | Test coverage | Overall observation |
|---|---|---|
| Environment and setup | Local application, Postman collection and environment | Setup completed |
| Authentication and session handling | Valid login, invalid login, missing credentials, token use | Valid login succeeded; invalid login attempts returned HTTP 401 |
| Basket authorization | Own basket, modified basket ID, missing token, cross-user basket access | Cross-user basket retrieval was demonstrated |
| Search input handling | Normal, empty, apostrophe, script-shaped and special-character inputs | No SQL injection or XSS was demonstrated |
| Error handling | Invalid API-looking path | Application HTML returned with HTTP 200 |
| Burp Suite | Proxy capture and Repeater request replay | Selected requests were captured and replayed |

For the full test-by-test status and screenshot references, see [`03-Test-Cases/API-Test-At-a-Glance.md`](03-Test-Cases/API-Test-At-a-Glance.md).

For detailed observations and test results, see [`03-Test-Cases/API-Test-Results.md`](03-Test-Cases/API-Test-Results.md).

### Burp Suite request/response records

The [`02-Burp/`](02-Burp/) folder contains:
- A folder README describing the Burp testing artifacts.
- `Notes/burp-testing-notes.md`, documenting the proxy and Repeater workflow.
- Eight selected request/response `.txt` records covering login behavior, basket access control, and product search.

The most important record is [`05-basket-user2-idor-test.txt`](02-Burp/Repeater-Requests/05-basket-user2-idor-test.txt), which documents the cross-user basket access test. The associated screenshots remain in `04-Evidence/`.

**Transcription limitation:** The `.txt` files were prepared from the visible screenshots. Values that were not legible or should not be public (such as bearer tokens and passwords) are represented by placeholders. They are not complete raw HTTP exports. Refer to the screenshots for the original visual evidence.

## Key Finding: BOLA / IDOR in Basket Retrieval

**Affected endpoint:** `GET /rest/basket/{basketId}`

The assessment demonstrated that User 1 could retrieve User 2's basket by changing the basket identifier while retaining User 1's bearer token.

### Reproduction summary

1. Authenticate as User 1.
2. Request User 1's own basket.
3. Note the basket identifier.
4. Change the basket identifier to User 2's basket identifier.
5. Send the modified request using the same User 1 bearer token.
6. Observe that the server returns the other basket instead of denying access.

The local lab returned HTTP `200 OK` for the modified basket request. The Juice Shop “View Basket” challenge was also shown as solved.

### Recommended remediation

- Enforce server-side ownership checks for every basket operation.
- Derive the authorized user identity from the validated session or token.
- Verify that the requested basket belongs to the authenticated user before returning or modifying it.
- Apply authorization checks to read, update, delete, and checkout-related operations.
- Add regression tests that attempt cross-user access.

The project report assesses this finding as **Medium** for this lab exercise. This is a project-level assessment, not a formal CVSS score.

## Important Test Notes

- The search tests using an apostrophe and script-shaped input did not demonstrate SQL injection or XSS. HTTP 200 responses and empty search results are not proof of exploitability.
- The unauthenticated `whoami` request returned an empty user object with HTTP 200; the evidence was not sufficient to establish an authentication bypass.
- The invalid API-looking path returned the Juice Shop HTML application with HTTP 200. This was documented as an observation, not a confirmed vulnerability.
- The `Postman-Token` header is not the application's bearer authentication token. A login succeeding without that header does not demonstrate an authentication weakness.

## Reports and Evidence

- **At-a-glance results:** [`03-Test-Cases/API-Test-At-a-Glance.md`](03-Test-Cases/API-Test-At-a-Glance.md)
- **Detailed test results:** [`03-Test-Cases/API-Test-Results.md`](03-Test-Cases/API-Test-Results.md)
- **Full assessment report:** [`05-Reports/API-Security-Assessment.md`](05-Reports/API-Security-Assessment.md)
- **Burp request/response records:** [`02-Burp/Repeater-Requests/`](02-Burp/Repeater-Requests/)
- **Burp workflow notes:** [`02-Burp/Notes/burp-testing-notes.md`](02-Burp/Notes/burp-testing-notes.md)
- **Screenshots:** `04-Evidence/`

The screenshots provide evidence of the requests, responses, and tool configuration. Ensure all referenced evidence files are included in the repository.

## Security and Evidence Handling

Before publishing this repository:

- Do not commit raw HAR files containing authentication data.
- Do not commit passwords, bearer tokens, session cookies, or other secrets.
- Redact authentication material and personal account details from screenshots.
- Use only lab test accounts and local targets.
- Keep exported Postman environments free of token values and credentials.

## Disclaimer

This project was created for educational purposes using a deliberately vulnerable OWASP Juice Shop instance in a local lab. Perform security testing only on systems you own or have explicit permission to assess. The results are limited to the endpoints and test cases documented in this repository.

## Conclusion

This project demonstrates a practical API security testing workflow using Postman and Burp Suite. It covers request organization, authentication testing, token reuse, object-level authorization checks, input handling, error observation, request interception, and evidence-based reporting. The primary confirmed result is unauthorized cross-user basket retrieval caused by insufficient object-level authorization in the tested local lab.
