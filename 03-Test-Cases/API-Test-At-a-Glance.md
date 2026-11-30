# OWASP Juice Shop – API Security Testing

## At-a-glance test results

**Assessment:** Local OWASP Juice Shop API security testing lab  
**Total test cases:** 39  
**Results:** 26 PASS · 4 FAIL · 8 OBSERVED · 1 INCONCLUSIVE

> **Key finding — Basket IDOR / BOLA:** User 1's bearer token retrieved User 2's basket after the basket ID was changed. Server-side basket ownership validation is required.

## Result legend

| Status | Meaning |
|---|---|
| **PASS** | Observed behavior matched the expected behavior for that test. |
| **FAIL** | The test demonstrated the security weakness being tested. |
| **OBSERVED** | Behavior was recorded, but the evidence does not establish a vulnerability. |
| **INCONCLUSIVE** | Available evidence does not establish the expected security property or impact. |

## Test cases by category

### 01 | Environment & setup

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-01 | Project workspace structure | `Project folders for Postman, Burp, test cases, evidence and reports` | **PASS** | Project folders are present. | AST-1 Project Structure.png |
| AST-02 | Postman workspace and collection | `Juice Shop API collection and local environment` | **PASS** | Workspace and collection are configured. | AST-2 Postman 1.png; AST-3 Postman 2.png |
| AST-03 | Juice Shop availability | `Open the local Juice Shop application` | **PASS** | Juice Shop loads in the browser. | AST-4 Juice Shop.png |
| AST-04 | Establish test session | `Log in through the Juice Shop interface` | **PASS** | Browser evidence shows login and authenticated activity. | AST-5 Juice Shop login.png |
| AST-05 | Inspect authentication response | `Review login response in browser developer tools` | **PASS** | Login response contains an authentication token. | AST-6 Juice Shop Authentication Token.png |

### 02 | Authentication & session handling

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-06 | Configure Postman login request | `POST /rest/user/login with JSON credentials` | **PASS** | Login request is configured. | AST-7 Postman Request login.png |
| AST-07 | Successful login – Postman | `Valid lab credentials` | **PASS** | HTTP 200; authentication object and token returned. | AST-8 Postman Response.png |
| AST-08 | Store token and basket ID | `Post-response script saves token and basketId` | **PASS** | Environment variables are populated for later requests. | AST-9 Postman Script.png; AST-10 Postman Environment Data Updated.png |
| AST-09 | Current-user request without usable token | `GET /rest/user/whoami without usable authorization` | **INCONCLUSIVE** | HTTP 200 with an empty user object; authentication enforcement needs retesting. | AST-11 Postman Request and Response Current User without Authentication Token.png |
| AST-10 | Current-user request with token variable | `GET /rest/user/whoami using Bearer {{token}}` | **OBSERVED** | Request uses the token variable; captured response shows an empty user object. | AST-11 Postman Request and Response Current User.png |
| AST-12 | Login with incorrect password | `POST /rest/user/login with incorrect password` | **PASS** | HTTP 401; generic invalid email or password message. | AST-14 Postman Requestand Respose Login with Wrong Password.png; AST-15 Postman Respose Login with Wrong Password.png |
| AST-26 | Login with invalid email | `POST /rest/user/login with invalid account identifier` | **PASS** | HTTP 401; generic invalid email or password message. | AST-29 Postman Wrong Email.png |
| AST-27 | Login with missing credentials | `POST /rest/user/login with empty credential fields` | **PASS** | HTTP 401; generic invalid email or password message. | AST-30 Postman Missing Emai or Passwordl.png |
| AST-29 | Postman login assertions | `Run the login request's post-response tests` | **PASS** | 3/3 Postman assertions passed. | AST-31 Postman Login test for Burp Suite.png |
| AST-34 | Login without Postman-Token header | `POST /rest/user/login without Postman-Token header` | **PASS** | HTTP 200; login still succeeds. This is not the bearer authentication token. | AST-36 BurbSuite Missing Postman Token.png |

### 03 | Basket access control & authorization

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-11 | Retrieve original basket ID | `GET /rest/basket/{{basketId}}` | **PASS** | HTTP 200; basket ID 6 and user ID 26 shown. | AST-12 Postman Request and Response Basket Number.png; AST-13 Postman Response Basket Number.png |
| AST-13 | Establish second-user test session | `Log in as a second lab user` | **PASS** | Second session and basket ID 7 are identified in browser evidence. | AST-16 Juice Shop login as Second User.png |
| AST-14 | Record User 1's original basket | `GET /rest/basket/6 using User 1 token` | **PASS** | Response identifies basket 6 and user ID 26. | AST-17 Postman Resonse for Original Basket Number User 1.png |
| AST-15 | Change basket identifier | `Request basket 7 while retaining User 1 session` | **FAIL** | HTTP 200; basket 7 is returned despite belonging to another user. | AST-18 Postman Resonse for Manipulate Basket Number User 1.png |
| AST-16 | Confirm cross-user basket access in UI | `View another user's basket` | **FAIL** | Juice Shop displays the View Basket challenge as solved. | AST-19 OWASP Juice Shop Challenge Solved.png |
| AST-17 | Access another basket without authorization | `GET /rest/basket/7 without bearer token` | **PASS** | HTTP 401; Authorization header is missing. | AST-20 Postman User 1 Failed Accessing User 2's Basket without Any Authentication Token.png |
| AST-18 | Access another basket with User 1 token | `GET /rest/basket/7 using User 1 bearer token` | **FAIL** | HTTP 200; another user's basket is returned with User 1 token. | AST-20 Postman User 1 Successfully Accessed User 2's Basket with Same Authentication Token.png |
| AST-28 | Retrieve own basket – Postman | `GET /rest/basket/6 using configured bearer token` | **PASS** | HTTP 200; own basket is returned. | AST-31 Postman Basket Access for User 1.png |
| AST-35 | Retrieve own basket – Burp Repeater | `GET /rest/basket/6 with valid bearer token` | **PASS** | HTTP 200; basket 6 is returned. | AST-37 BurbSuite Basket Access with Original Number.png |
| AST-36 | Change basket ID – Burp Repeater | `GET /rest/basket/7 with the same bearer token` | **FAIL** | HTTP 200; basket 7 is returned. | AST-38 BurbSuite Basket Access with User 2's Number by User 1.png |

### 04 | Search endpoint & input handling

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-19 | Normal product search | `GET /rest/products/search?q=apple` | **PASS** | HTTP 200; Apple Juice product data returned. | AST-21 Postman Input Validation 1 (apple).png; AST-22 Postman Input Validation 1 (apple) Response.png |
| AST-20 | Apostrophe input | `Search parameter q='` | **OBSERVED** | HTTP 200; empty data array. No SQL injection demonstrated. | AST-23 Postman Input Validation 2 (').png |
| AST-21 | XSS-shaped input | `q=<script>alert(1)</script>` | **OBSERVED** | HTTP 200; empty data array. No script execution or reflection demonstrated. | AST-24 Postman Input Validation 3 (scriptalert(1)script).png |
| AST-22 | Random text input | `Random alphanumeric value in q` | **PASS** | HTTP 200; search handled the input without visible application error. | AST-25 Postman Input Validation 4 (any character or number).png |
| AST-23 | Special-character input | `Special characters in q` | **OBSERVED** | HTTP 200; a product record is returned. | AST-26 Postman Input Validation 5 (Special Character).png |
| AST-24 | Combined special-character input | `Query shown as @#$&` | **OBSERVED** | HTTP 200; product ID 17 and product details returned. | AST-27 Postman Input Validation 5 (Special Character) Result.png |
| AST-37 | Capture normal search traffic in Burp | `GET /rest/products/search?q=apple` | **PASS** | Burp HTTP history captures the request and HTTP 200 response. | AST-39 BurbSuite Search Items.png |
| AST-38 | Search with empty query | `GET /rest/products/search?q=` | **OBSERVED** | HTTP 200; large product response, not an empty result. | AST-40 BurbSuite Search Items Empty.png |
| AST-39 | Manipulate search query in Burp | `Modified query containing encoded apostrophe (%27)` | **OBSERVED** | HTTP 200; short response. No SQL error or extracted data shown. | AST-41 BurbSuite Search Items Manipulation.png |

### 05 | Error handling & endpoint behavior

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-25 | Request invalid API-looking path | `GET /invalid-api-endpoint` | **OBSERVED** | HTTP 200; Juice Shop HTML application returned instead of structured API 404. | AST-28 Postman invalid APIt.png |

### 06 | Burp Suite proxy & repeater validation

| Test ID | Test case | Request / input | Result | Key observation | Evidence file(s) |
|---|---|---|---|---|---|
| AST-30 | Capture Postman traffic in Burp Proxy | `Send login request through configured local proxy` | **PASS** | Burp HTTP history captures POST /rest/user/login with HTTP 200. | AST-32 BurbSuite Successfully Captured.png |
| AST-31 | Replay valid login in Burp Repeater | `POST /rest/user/login with valid lab credentials` | **PASS** | HTTP 200; authentication response returned. | AST-33 BurbSuite Successfully Login.png |
| AST-32 | Replay invalid login in Burp Repeater | `POST /rest/user/login with invalid credentials` | **PASS** | HTTP 401; generic invalid email or password response. | AST-34 BurbSuite Wrong Email or Password.png |
| AST-33 | Replay login with missing fields in Burp | `POST /rest/user/login with empty credential values` | **PASS** | HTTP 401; generic credential error returned. | AST-35 BurbSuite Missing Email or Password.png |

## Confirmed finding

**F-01 – Insecure Direct Object Reference (IDOR) / Broken Object Level Authorization (BOLA)**

- **Endpoint:** `GET /rest/basket/{basketId}`
- **Evidence:** User 1's authenticated request for basket `6` succeeded, and changing the identifier to `7` returned another user's basket.
- **Assessment in the detailed report:** Medium.
- **Recommended focus:** Enforce server-side ownership checks for every basket read and update operation; do not rely on an unpredictable or client-supplied basket identifier.

## Reporting notes

- **Scope:** Local OWASP Juice Shop lab only. These results do not represent a production assessment.
- Search input probes did **not** demonstrate SQL injection or XSS.
- The current-user endpoint and invalid API path observations require follow-up as described in the detailed report.
- Evidence filenames are preserved as references. Redact bearer tokens, passwords, session identifiers, and personal account details before publishing screenshots.

## Evidence directory

Store the referenced screenshots in the project's evidence directory and keep filenames consistent with the table above.
