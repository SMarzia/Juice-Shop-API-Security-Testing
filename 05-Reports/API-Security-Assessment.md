# API Security Assessment Report
## OWASP Juice Shop – Local API Security Testing

| Report detail | Value |
|---|---|
| Project | OWASP Juice Shop API Security Testing |
| Target | Local OWASP Juice Shop instance |
| Target base URL | `http://127.0.0.1:3000` |
| Testing tools | Postman, Burp Suite Community Edition |
| Supporting tools | Web browser and browser developer tools |
| Assessment type | Controlled, manual API security testing |
| Report status | Completed for the test cases documented below |

---

## 1. Executive Summary

This project assessed selected API security behaviors of a locally hosted OWASP Juice Shop instance. Testing focused on authentication and session handling, basket access control, search input handling, error behavior, and request inspection using Postman and Burp Suite.

A total of **39 test cases** were documented:

| Result | Count | Meaning |
|---|---:|---|
| PASS | 26 | The observed response matched the expected behavior for the test |
| FAIL | 4 | The test demonstrated the weakness being examined |
| OBSERVED | 8 | Behavior was recorded, but the evidence does not establish a vulnerability |
| INCONCLUSIVE | 1 | The available evidence was insufficient to confirm the expected security property |
| **Total** | **39** | |

The most significant result was a **Broken Object Level Authorization (BOLA/IDOR) issue in basket access**. While authenticated as User 1, changing the basket identifier in the request allowed retrieval of User 2's basket. The server returned HTTP `200 OK` and the other basket's data instead of denying access.

The search-input tests did not demonstrate SQL injection or cross-site scripting. The apostrophe and script-shaped inputs returned HTTP `200 OK` with empty search results. No database error, script execution, or reflected payload was demonstrated by the captured evidence.

This assessment was performed against a deliberately vulnerable training application running locally. The findings should not be interpreted as evidence about any production system.

## 2. Assessment Objectives

The objectives were to:

1. Verify the basic API login flow and observe authentication responses.
2. Examine how bearer tokens are used in subsequent API requests.
3. Test whether basket resources are restricted to their respective owners.
4. Submit normal, empty, malformed-looking, and special-character search values.
5. Observe how the application responds to invalid paths and invalid login attempts.
6. Capture and replay API requests using Burp Suite Proxy and Repeater.
7. Record reproducible evidence and provide remediation guidance for confirmed weaknesses.

## 3. Scope

### 3.1 In-scope components

The assessment covered the local OWASP Juice Shop API endpoints and behaviors exercised in the recorded test cases:

- `POST /rest/user/login`
- `GET /rest/user/whoami`
- `GET /rest/basket/{basketId}`
- `GET /rest/products/search?q={query}`
- An invalid API-looking path: `/invalid-api-endpoint`

Testing also covered the use of authentication tokens, basket identifiers, query parameters, and request replay through Burp Suite.

### 3.2 Out of scope

The available test evidence does not document a full application-wide penetration test. The following were not established as completed assessment activities:

- Comprehensive testing of every API endpoint.
- Automated vulnerability scanning or exhaustive fuzzing.
- Source-code review.
- Infrastructure, operating-system, or network penetration testing.
- Production-system testing.
- A complete review of all OWASP API Security Top 10 categories.

## 4. Test Environment

| Component | Configuration / purpose |
|---|---|
| Application | OWASP Juice Shop |
| Hosting | Local lab instance |
| Application address | `http://127.0.0.1:3000` |
| API client | Postman |
| Interception and replay | Burp Suite Community Edition |
| Proxy listener | `127.0.0.1:8080` |
| Test accounts | Two separate Juice Shop lab users |
| Browser | Used to interact with the application and verify selected behavior |

The application was accessed through the local loopback interface. Postman requests were configured to use a local environment, including the base URL and authentication-related variables. Burp Suite was used to capture and replay selected requests.

**Credential and token handling:** Passwords, bearer tokens, and session values are sensitive. They should remain redacted in screenshots and should not be committed to a public repository.

## 5. Methodology

Testing was performed manually and in a controlled sequence.

### 5.1 Environment and request preparation

- Confirmed that the local Juice Shop application was reachable.
- Prepared a Postman collection and local environment.
- Configured the API base URL.
- Captured baseline application and tool screenshots.

### 5.2 Authentication testing

- Submitted a login request with valid lab credentials.
- Reviewed the response for the authentication object and token.
- Used the token in subsequent authenticated requests.
- Tested invalid and empty login credentials.
- Inspected selected login traffic in Burp Suite.

### 5.3 Basket authorization testing

- Identified the basket associated with User 1.
- Established a second lab-user session and identified the second basket.
- Requested User 1's own basket.
- Changed the basket identifier while retaining User 1's authentication token.
- Compared the responses and checked the corresponding application challenge behavior.

### 5.4 Search input testing

The product search endpoint was tested with:

- A normal search term (`apple`).
- An apostrophe.
- A script-shaped input.
- Random alphanumeric text.
- Special characters.
- An empty query.
- A modified query replayed through Burp Suite.

The purpose was to observe response behavior and look for evidence of injection. A successful HTTP response alone was not treated as proof of a vulnerability.

### 5.5 Error handling and traffic inspection

- Requested an invalid API-looking path.
- Reviewed the returned status and content type/body.
- Captured selected requests in Burp Proxy.
- Replayed login and basket requests in Burp Repeater.

## 6. Results at a Glance

The complete test inventory, observations, and evidence filenames are provided in:

`03-Test-Cases/API-Test-At-a-Glance.md`

| Test category | Main coverage | Key outcome |
|---|---|---|
| Environment and setup | Local application, workspace and session preparation | Baseline setup completed |
| Authentication and session handling | Login, invalid credentials, token use and current-user request | Valid login succeeded; invalid login attempts returned `401` |
| Basket access control and authorization | Own basket, modified basket ID, missing token and cross-user access | Cross-user basket access demonstrated |
| Search endpoint and input handling | Normal, empty, apostrophe, script-shaped and special-character input | No SQL injection or XSS demonstrated |
| Error handling and endpoint behavior | Invalid API-looking path | Application HTML returned with `200 OK` |
| Burp Suite proxy and Repeater | Capture and replay of login and basket requests | Selected traffic successfully captured and replayed |

## 7. Findings

### F-01 – Broken Object Level Authorization (BOLA) / IDOR in Basket Retrieval

| Attribute | Assessment |
|---|---|
| Finding ID | F-01 |
| Affected endpoint | `GET /rest/basket/{basketId}` |
| Affected behavior | Access to a basket using a modified basket identifier |
| Result | Confirmed in the local lab |
| Assessment severity | Medium (project assessment) |
| Related test cases | Basket access control and authorization tests |

#### Description

The basket endpoint accepted a basket identifier supplied in the URL. During testing, User 1 was authenticated and successfully retrieved their own basket. The basket identifier was then changed to the identifier associated with User 2, while keeping User 1's bearer token.

The modified request returned `HTTP 200 OK` and the response contained the other basket's data. This demonstrates that the endpoint did not adequately enforce basket ownership for the tested read operation.

#### Evidence and reproduction summary

1. Authenticate as User 1.
2. Retrieve User 1's basket using the valid bearer token.
3. Confirm the original basket identifier.
4. Change the URL basket identifier to the second user's basket identifier.
5. Send the request without changing User 1's bearer token.
6. Observe that the server returns the second basket rather than denying access.

The recorded test evidence includes the successful own-basket request, the modified basket-ID request, and the corresponding Juice Shop challenge result. Burp Repeater was also used to replay the original and modified requests.

#### Security impact

If this behavior existed in a real application, an authenticated user could potentially access another user's basket by changing the object identifier. Depending on the data and operations exposed by related endpoints, this could result in unauthorized disclosure or manipulation of another user's shopping data.

The demonstrated evidence confirms unauthorized basket retrieval in this lab. It does not, by itself, establish that other users' accounts or unrelated resources are accessible.

#### Recommendation

- Enforce server-side ownership authorization on every basket operation.
- Derive the authorized user identity from the validated session or token.
- Verify that the requested basket belongs to the authenticated user before returning or modifying it.
- Apply the same authorization check to read, update, delete, and checkout-related operations.
- Return an appropriate denial response when a user attempts to access another user's basket.
- Add automated authorization tests that attempt cross-user access using different basket identifiers.

### F-02 – Search Input Tests Did Not Demonstrate SQL Injection or XSS

| Attribute | Assessment |
|---|---|
| Finding ID | F-02 |
| Endpoint | `GET /rest/products/search?q={query}` |
| Result | No vulnerability demonstrated by the recorded tests |
| Status | Informational test outcome |

#### Description

The search endpoint was tested using normal text, an apostrophe, script-shaped input, random text, special characters, and an empty query.

The apostrophe and script-shaped input returned `HTTP 200 OK` with an empty data array. The captured evidence did not show a database error, altered query behavior, reflected script payload, or JavaScript execution.

A successful response or empty result is not sufficient to conclude that SQL injection or XSS exists.

#### Recommendation

- Retain parameterized database queries for search operations.
- Validate and normalize input according to the expected search parameter type.
- Apply context-appropriate output encoding wherever user-controlled data is rendered.
- Continue testing with controlled, reproducible cases and inspect both server responses and browser execution behavior before reporting an injection vulnerability.

**Conclusion:** The tests documented here do not establish SQL injection or cross-site scripting.

### F-03 – Current-User Endpoint Behavior Requires Further Verification

| Attribute | Assessment |
|---|---|
| Finding ID | F-03 |
| Endpoint | `GET /rest/user/whoami` |
| Result | Inconclusive |
| Reason | Captured response showed an empty user object |

The recorded request without a usable token returned HTTP `200 OK` with an empty user object. A request using the token variable also showed an empty user object in the captured evidence.

The available screenshots do not establish whether the token variable was populated correctly at the time of the request, whether the token was accepted, or what the endpoint is expected to return in each state.

**Recommendation:** Repeat the test with a freshly obtained token. Compare the request with no Authorization header, an invalid token, and a valid token. Record the complete status code and response body for each case. Do not classify this behavior as an authentication bypass without further evidence.

### F-04 – Invalid API-Looking Path Returned the Application HTML

| Attribute | Assessment |
|---|---|
| Finding ID | F-04 |
| Requested path | `/invalid-api-endpoint` |
| Observed result | `HTTP 200 OK` with Juice Shop HTML |
| Status | Observation; not confirmed as a vulnerability |

The invalid path returned the application HTML rather than a structured API error response. This may be related to the application's frontend routing or fallback behavior.

**Recommendation:** If the API and frontend routing are intended to be separate, return a consistent API `404 Not Found` response for unknown API routes. Further route-specific testing is needed before treating this behavior as a security issue.

## 8. Authentication and Error-Handling Observations

The recorded login tests showed:

- Valid credentials returned `HTTP 200 OK` and an authentication object.
- Incorrect credentials returned `HTTP 401 Unauthorized` with the message `Invalid email or password.`
- Empty credential fields also returned `HTTP 401 Unauthorized` with the same generic message.
- The login request succeeded when the `Postman-Token` header was absent.

The `Postman-Token` header is distinct from the application's bearer authentication token. Its absence did not prevent the valid login request in the recorded test. This should not be interpreted as an authentication weakness.

## 9. Limitations

- The assessment was limited to the local OWASP Juice Shop training environment.
- Testing was manual and limited to the documented requests and inputs.
- The evidence does not establish coverage of every API endpoint or every OWASP API Security Top 10 risk.
- Search probes did not demonstrate SQL injection or XSS; they do not prove that all search-related code is free from these weaknesses.
- The current-user endpoint behavior remains inconclusive.
- The invalid-path response was observed but not confirmed as a security vulnerability.
- Severity ratings are project-level assessments, not the result of a formal CVSS scoring exercise.

## 10. Recommendations and Next Steps

### Priority 1 – Address the confirmed basket authorization issue

1. Enforce object-level ownership checks on the basket endpoint.
2. Review related basket operations for the same authorization pattern.
3. Add regression tests using two separate user accounts.
4. Verify that User 1 cannot read or modify User 2's basket.

### Priority 2 – Complete inconclusive checks

1. Repeat the current-user endpoint test with verified valid, invalid, and absent tokens.
2. Record status codes and response bodies separately.
3. Review unknown API route behavior if consistent API error handling is a project requirement.

### Priority 3 – Improve evidence and reporting

1. Keep request and response evidence for each test.
2. Redact credentials, bearer tokens, and session identifiers.
3. Keep the test inventory and detailed report synchronized.
4. Record retest results after any remediation.

## 11. Conclusion

The local API security assessment documented 39 test cases across six categories. The principal security issue demonstrated was unauthorized access to another user's basket by changing the basket identifier while retaining the original user's bearer token. This is consistent with a Broken Object Level Authorization (BOLA/IDOR) weakness.

The recorded search-input tests did not demonstrate SQL injection or XSS. The current-user endpoint requires further verification, and the invalid API-looking path behavior was recorded as an observation rather than a confirmed vulnerability.

The project demonstrates a manual API testing workflow using Postman and Burp Suite, including authentication testing, authorization testing, request manipulation, response analysis, evidence collection, and remediation reporting.

## 12. Evidence and Supporting Files

| Resource | Project location |
|---|---|
| At-a-glance test inventory | `03-Test-Cases/API-Test-At-a-Glance.md` |
| Test screenshots | Project evidence directory |
| API collection | Postman collection in the project |
| Proxy and Repeater evidence | Screenshots referenced in the test inventory |
| This report | `05-Reports/API-Security-Assessment.md` |

---

**End of Report**
