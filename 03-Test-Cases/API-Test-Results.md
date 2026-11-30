# API Security Testing -- Test Results

**Project:** OWASP Juice Shop API Security Testing\
**Target:** `http://127.0.0.1:3000`\
**Tools:** Postman, Burp Suite Community Edition, OWASP Juice Shop\
**Test environment:** Local lab instance\
**Evidence:** `../04-Evidence/AST-1` through `AST-41` (see evidence
references in each test)

> **Credential handling:** Test account identifiers, passwords, bearer
> tokens, and other authentication secrets are intentionally omitted
> from this report. Do not commit raw tokens, passwords, or unredacted
> authentication responses to a public repository.

------------------------------------------------------------------------

## 1. Executive summary

The API tests confirmed that the local Juice Shop instance supports
successful authentication, issues an authentication token, and allows
authenticated requests to retrieve basket data. Postman's login tests
reported **3/3 assertions passed** for the successful login case.

The most significant finding is an **object-level authorization weakness
(IDOR/BOLA)** in basket retrieval. A request authenticated with User 1's
bearer token successfully retrieved basket ID `7`, which the preceding
test evidence associates with another user. The application also
displayed the Juice Shop "View Basket" challenge as solved. A request
for the same basket without an Authorization header returned
`401 Unauthorized`.

Input tests using a normal search term, an apostrophe, an XSS-shaped
string, random text, special characters, and an empty query returned
HTTP `200`. These responses demonstrate how the endpoint handled the
supplied inputs, but they do **not** by themselves prove SQL injection
or cross-site scripting. No SQL error, extracted database content,
reflected executable payload, or script execution is shown in the
supplied evidence.

An invalid API-looking path returned HTTP `200` with the Juice Shop HTML
application rather than a structured API `404`. This is recorded as an
error-handling/routing observation, not as a confirmed security
vulnerability.

### Findings at a glance

  -----------------------------------------------------------------------
  ID                      Finding                 Assessment
  ----------------------- ----------------------- -----------------------
  F-01                    Authenticated user can  **Confirmed -- Medium**
                          retrieve another user's 
                          basket by changing the  
                          basket ID               

  O-01                    Invalid API path        Observation
                          returns the application 
                          HTML with HTTP 200      

  O-02                    Unauthenticated         Needs further
                          `whoami` request        verification
                          returned an empty user  
                          object with HTTP 200    

  O-03                    Search input probes     No confirmed injection
                          returned HTTP 200; no   finding
                          SQLi/XSS impact was     
                          demonstrated            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Scope and test approach

The supplied evidence covers:

-   Local Juice Shop setup and Postman environment configuration.
-   Login using valid and invalid credentials.
-   Token and basket ID extraction into the Postman environment.
-   Current-user and basket API requests.
-   Basket ID manipulation and cross-user basket access.
-   Search endpoint input handling.
-   Invalid endpoint and missing-credential behavior.
-   Sending Postman traffic through Burp Suite and replaying requests in
    Repeater.

The tests were performed against the local lab target shown in the
screenshots. The results should not be interpreted as an assessment of
any production system.

------------------------------------------------------------------------

## 3. Detailed test results

**Result terminology**

-   **PASS:** The observed behavior matched the stated expected behavior
    for the test.
-   **FAIL:** The application demonstrated the security weakness being
    tested.
-   **OBSERVED:** The behavior was recorded, but it is not enough to
    establish a security vulnerability.
-   **INCONCLUSIVE:** The evidence does not establish the expected
    security property or impact.

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Test ID    Test case           Request / input                       Expected result   Observed result                Outcome        Evidence
  ---------- ------------------- ------------------------------------- ----------------- ------------------------------ -------------- --------------------------------------------------------------------------------------------------
  AST-01     Project workspace   Project folders for Postman, Burp,    A structured      The terminal screenshot shows  PASS           `AST-1 Project Structure.png`
             structure           test cases, evidence, and reports     workspace exists  the project folders                           
                                                                       for the                                                         
                                                                       assessment                                                      

  AST-02     Postman workspace   Juice Shop API collection and local   Collection and    Postman workspace and          PASS           `AST-2 Postman 1.png`, `AST-3 Postman 2.png`
             and collection      environment                           environment are   collection setup are shown                    
             setup                                                     available for                                                   
                                                                       requests                                                        

  AST-03     Confirm Juice Shop  Open local Juice Shop in the browser  Local application Juice Shop loads in the        PASS           `AST-4 Juice Shop.png`
             is running                                                is reachable      browser                                       

  AST-04     Establish a test    Log in through the Juice Shop         A valid session   Browser network evidence shows PASS           `AST-5 Juice Shop login.png`
             session             interface using the lab test account  is established    the login request and                         
                                                                                         authenticated application                     
                                                                                         activity                                      

  AST-05     Inspect             Review login response in browser      Successful login  The response contains an       PASS           `AST-6 Juice Shop Authentication Token.png`
             authentication      developer tools                       response contains `authentication.token` field;                 
             response                                                  an authentication the token is not reproduced                   
                                                                       token             here                                          

  AST-06     Configure Postman   `POST /rest/user/login` with JSON     Login request is  Postman request is configured  PASS           `AST-7 Postman Request login.png`
             login request       credentials                           correctly         for the login endpoint                        
                                                                       configured                                                      

  AST-07     Successful login in `POST /rest/user/login` with valid    HTTP 200 and      HTTP `200 OK`; response        PASS           `AST-8 Postman Response.png`
             Postman             lab credentials                       authentication    contains an authentication                    
                                                                       object            object and token                              

  AST-08     Save token and      Postman post-response script reads    Token and basket  Script uses                    PASS           `AST-9 Postman Script.png`, `AST-10 Postman Environment Data Updated.png`
             basket ID           the login response and sets           ID are stored for `pm.environment.set` for                      
             automatically       environment variables                 later requests    `token` and `basketId`; the                   
                                                                                         environment screenshot shows                  
                                                                                         both values populated                         

  AST-09     Request             `GET /rest/user/whoami`               Endpoint should   One screenshot shows an empty  INCONCLUSIVE   `AST-11 Postman Request and Response Current User without Authentication Token.png`
             current-user                                              return only the   `user` object with HTTP                       
             endpoint without                                          authenticated     `200 OK`; no user details are                 
             usable                                                    user's            visible in that response                      
             authorization                                             information and                                                 
                                                                       should enforce                                                  
                                                                       authentication                                                  

  AST-10     Request             `GET /rest/user/whoami` using Bearer  Return the        The request configuration uses OBSERVED       `AST-11 Postman Request and Response Current User.png`
             current-user        `{{token}}`                           authenticated     the `{{token}}` variable; the                 
             endpoint with token                                       user's            captured response shown in the                
             variable                                                  information       evidence is an empty user                     
                                                                                         object                                        

  AST-11     Retrieve the        `GET /rest/basket/{{basketId}}`       Return the        Response is HTTP `200 OK`;     PASS           `AST-12 Postman Request and Response Basket Number.png`,
             original basket ID                                        current user's    basket ID `6` and user ID `26`                `AST-13 Postman Response Basket Number.png`
                                                                       basket            are visible                                   

  AST-12     Login with          `POST /rest/user/login` with an       Reject            HTTP `401 Unauthorized`;       PASS           `AST-14 Postman Requestand Respose Login with Wrong Password.png`,
             incorrect password  incorrect password                    authentication    response says                                 `AST-15 Postman Respose Login with Wrong Password.png`
                                                                                         `Invalid email or password.`                  

  AST-13     Establish a         Log in to the Juice Shop browser as a A separate user   Browser evidence shows a       PASS           `AST-16 Juice Shop login as Second User.png`
             second-user test    second lab user                       session and       second session and a request                  
             session                                                   basket can be     for basket ID `7`                             
                                                                       identified for                                                  
                                                                       authorization                                                   
                                                                       testing                                                         

  AST-14     Record User 1's     Request basket ID `6` using User 1's  Return User 1's   Response shows basket ID `6`   PASS           `AST-17 Postman Resonse for Original Basket Number User 1.png`
             original basket     token                                 own basket        and user ID `26`                              

  AST-15     Change basket       Change the basket path from           The server should Response is HTTP `200 OK`;     FAIL           `AST-18 Postman Resonse for Manipulate Basket Number User 1.png`
             identifier          `/rest/basket/6` to `/rest/basket/7`  deny access to a  basket ID `7` is returned. The                
                                 while retaining the authenticated     basket belonging  evidence indicates a different                
                                 session                               to another user   user association                              

  AST-16     Confirm cross-user  View another user's basket            Access should be  Juice Shop displays "You       FAIL           `AST-19 OWASP Juice Shop Challenge Solved.png`
             basket access in                                          blocked by        successfully solved a                         
             the application                                           object-level      challenge: View Basket (View                  
                                                                       authorization     another user's shopping                       
                                                                                         basket.)"                                     

  AST-17     Access another      `GET /rest/basket/7` without a bearer Reject            HTTP `401 Unauthorized`;       PASS           `AST-20 Postman User 1 Failed Accessing User 2's Basket without Any Authentication Token.png`
             basket without an   token                                 unauthenticated   response identifies the                       
             Authorization                                             access            missing Authorization header                  
             header                                                                                                                    

  AST-18     Access another      `GET /rest/basket/7` with the same    Deny access to    HTTP `200 OK`; basket ID `7`   FAIL           `AST-20 Postman User 1 Successfully Accessed User 2's Basket with Same Authentication Token.png`
             basket with User    token used for User 1's own basket    another user's    is returned using the                         
             1's bearer token                                          basket            authenticated request                         

  AST-19     Search for a normal `GET /rest/products/search?q=apple`   Return matching   HTTP `200 OK`; response        PASS           `AST-21 Postman Input Validation 1 (apple).png`,
             product term                                              product data      contains product data                         `AST-22 Postman Input Validation 1 (apple) Response.png`
                                                                                         including Apple Juice                         

  AST-20     Search with an      Search parameter `q='`                Handle input      HTTP `200 OK`; response data   OBSERVED       `AST-23 Postman Input Validation 2 (').png`
             apostrophe                                                safely without    array is empty                                
                                                                       server error or                                                 
                                                                       unintended query                                                
                                                                       behavior                                                        

  AST-21     Search with an      `q=<script>alert(1)</script>`         Input should not  HTTP `200 OK`; response data   OBSERVED       `AST-24 Postman Input Validation 3 (scriptalert(1)script).png`
             XSS-shaped payload                                        execute as script array is empty. No script                     
                                                                       or be reflected   execution or reflected payload                
                                                                       unsafely          is shown                                      

  AST-22     Search with random  Random alphanumeric text in `q`       Return no         HTTP `200 OK`; response is a   PASS           `AST-25 Postman Input Validation 4 (any character or number).png`
             text                                                      matching results  successful search response                    
                                                                       without an        with no matching data visible                 
                                                                       application error                                               

  AST-23     Search with a       Special-character input in `q`        Handle special    HTTP `200 OK`; a product       OBSERVED       `AST-26 Postman Input Validation 5 (Special Character).png`
             special character                                         characters        record is returned in the                     
                                                                       without server    response                                      
                                                                       failure or unsafe                                               
                                                                       behavior                                                        

  AST-24     Search with a       Query shown as `@#$&`                 Handle the        HTTP `200 OK`; response        OBSERVED       `AST-27 Postman Input Validation 5 (Special Character) Result.png`
             combined                                                  supplied          includes product ID `17` and                  
             special-character                                         characters safely product details                               
             string                                                                                                                    

  AST-25     Request an invalid  `GET /invalid-api-endpoint`           Preferably return HTTP `200 OK`; response is the OBSERVED       `AST-28 Postman invalid APIt.png`
             API-looking path                                          a meaningful API  Juice Shop HTML application                   
                                                                       `404` response    page, not a structured API                    
                                                                                         error                                         

  AST-26     Login with an       `POST /rest/user/login` with an       Reject            HTTP `401 Unauthorized`;       PASS           `AST-29 Postman Wrong Email.png`
             invalid email value invalid account identifier            authentication    generic                                       
                                                                       without           `Invalid email or password.`                  
                                                                       disclosing        response                                      
                                                                       account details                                                 

  AST-27     Login with missing  `POST /rest/user/login` with empty    Reject incomplete HTTP `401 Unauthorized`;       PASS           `AST-30 Postman Missing Emai or Passwordl.png`
             email and/or        credential fields                     credentials       generic                                       
             password                                                                    `Invalid email or password.`                  
                                                                                         response                                      

  AST-28     Retrieve own basket `GET /rest/basket/6` using the        Return the        HTTP `200 OK`; basket ID `6`   PASS           `AST-31 Postman Basket Access for User 1.png`
             through Postman     configured Bearer token               authenticated     is returned                                   
                                                                       user's basket                                                   

  AST-29     Confirm Postman     Run the login request's post-response Status,           Postman shows **3/3 tests      PASS           `AST-31 Postman Login test for Burp Suite.png`
             login assertions    tests                                 authentication    passed**                                      
                                                                       object, and                                                     
                                                                       account assertion                                               
                                                                       should pass                                                     

  AST-30     Capture Postman     Send the login request through the    Burp HTTP history Burp HTTP history shows        PASS           `AST-32 BurbSuite Successfully Captured.png`
             traffic in Burp     configured local proxy                should capture    `POST /rest/user/login` with                  
             Proxy                                                     the API request   HTTP `200`                                    

  AST-31     Replay valid login  `POST /rest/user/login` with valid    HTTP 200 and      Burp Repeater receives HTTP    PASS           `AST-33 BurbSuite Successfully Login.png`
             in Burp Repeater    lab credentials                       authentication    `200 OK` and an authentication                
                                                                       response          object                                        

  AST-32     Replay invalid      `POST /rest/user/login` with invalid  HTTP 401          Burp Repeater receives HTTP    PASS           `AST-34 BurbSuite Wrong Email or Password.png`
             login in Burp       credentials                                             `401 Unauthorized` and                        
             Repeater                                                                    `Invalid email or password.`                  

  AST-33     Replay login with   `POST /rest/user/login` with empty    HTTP 401          Burp Repeater receives HTTP    PASS           `AST-35 BurbSuite Missing Email or Password.png`
             missing credential  credential values                                       `401 Unauthorized` and the                    
             fields in Burp                                                              generic credential error                      

  AST-34     Omit the            `POST /rest/user/login` without the   Determine whether HTTP `200 OK` and              PASS           `AST-36 BurbSuite Missing Postman Token.png`
             Postman-Token       `Postman-Token` header                this              authentication response are                   
             header from login                                         client/request    returned                                      
                                                                       metadata header                                                 
                                                                       is required                                                     

  AST-35     Retrieve own basket `GET /rest/basket/6` with the valid   Return the        HTTP `200 OK`; basket ID `6`   PASS           `AST-37 BurbSuite Basket Access with Original Number.png`
             in Burp Repeater    bearer token                          authenticated     is returned                                   
                                                                       user's basket                                                   

  AST-36     Change basket ID in `GET /rest/basket/7` with the same    Deny access if    HTTP `200 OK`; response        FAIL           `AST-38 BurbSuite Basket Access with User 2's Number by User 1.png`
             Burp Repeater       bearer token                          basket belongs to returns basket ID `7`                         
                                                                       another user                                                    

  AST-37     Capture normal      `GET /rest/products/search?q=apple`   Burp should       Burp HTTP history shows the    PASS           `AST-39 BurbSuite Search Items.png`
             search traffic in                                         capture the       request and HTTP `200 OK`                     
             Burp                                                      search request    response                                      
                                                                       and response                                                    

  AST-38     Replay search with  `GET /rest/products/search?q=`        Return a          HTTP `200 OK`; response is     OBSERVED       `AST-40 BurbSuite Search Items Empty.png`
             an empty query                                            controlled empty  large (approximately 27 KB),                  
                                                                       result or         consistent with a broad                       
                                                                       documented        product result rather than an                 
                                                                       default behavior  empty result                                  

  AST-39     Manipulate the      Search query modified to an           Handle modified   HTTP `200 OK`; response length OBSERVED       `AST-41 BurbSuite Search Items Manipulation.png`
             search query in     apostrophe-like encoded value (`%27`) input safely;     is approximately 30 bytes. No                 
             Burp                                                      investigate       SQL error or extracted data is                
                                                                       errors or         shown                                         
                                                                       unexpected data                                                 
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Confirmed security finding

### F-01 -- Insecure Direct Object Reference / Broken Object Level Authorization in basket retrieval

**Severity:** Medium\
**Status:** Confirmed in the local lab\
**Affected endpoint:** `GET /rest/basket/{basketId}`\
**Relevant evidence:** AST-14, AST-16 through AST-20, AST-31, AST-37,
AST-38

**Description**

The basket endpoint accepts a basket identifier in the URL. The evidence
shows User 1 retrieving their own basket (`/rest/basket/6`) with a
bearer token. The basket response identifies basket ID `6` and user ID
`26`.

The basket identifier was then changed to `7` while retaining the same
authenticated user's bearer token. The server returned HTTP `200 OK` and
data for basket ID `7`. The Juice Shop browser subsequently displayed
the "View Basket" challenge as solved.

A request for basket `7` without an Authorization header returned
`401 Unauthorized`. This indicates that authentication is checked, but
the server does not correctly enforce whether the authenticated user is
authorized to access the specific basket object.

**Security impact**

An authenticated user may be able to access another user's basket by
changing the basket ID. Depending on basket contents and the data
returned by the endpoint, this can expose another user's shopping
information and associated metadata. The screenshots demonstrate access
to another basket object; they do not show a populated basket with
sensitive product contents.

**Recommendation**

-   Enforce server-side ownership checks for every basket retrieval.
-   Derive the authorized user identity from the validated
    session/token, not from client-controlled identifiers.
-   Verify that the requested basket belongs to the authenticated user
    before returning it.
-   Return `403 Forbidden` or an appropriate non-disclosing response
    when a user requests another user's basket.
-   Add automated authorization tests covering own-basket access,
    another user's basket, nonexistent basket IDs, and unauthenticated
    requests.

**Retest criteria**

Using User 1's token: 1. `GET /rest/basket/6` should continue to return
User 1's basket. 2. `GET /rest/basket/7` should be denied if basket `7`
belongs to User 2. 3. The response must not disclose the other user's
basket metadata or contents.

------------------------------------------------------------------------

## 5. Observations and tests requiring further verification

### O-01 -- Invalid API path returns HTML with HTTP 200

The request to `/invalid-api-endpoint` returned the Juice Shop HTML
application with HTTP `200 OK`, rather than a structured API
`404 Not Found`. This may be caused by the application's single-page
application fallback. Confirm whether API routes are intended to return
JSON errors and whether the fallback masks invalid API paths.

### O-02 -- Unauthenticated current-user request returned an empty object

The captured `GET /rest/user/whoami` response without a usable token
showed HTTP `200 OK` and an empty `user` object. No user information was
visible in that response. Repeat the test with a clean session and
compare the response with a valid authenticated request before deciding
whether this represents an access-control issue.

### O-03 -- Search input probes did not confirm SQL injection or XSS

The apostrophe, script-shaped payload, random text, special characters,
and modified query tests returned HTTP `200` responses. The supplied
screenshots do not show: - SQL syntax errors or database error
messages. - Unauthorized database records or data extraction. - A script
executing in the browser. - A payload reflected into an executable
HTML/JavaScript context.

Therefore, these tests should be recorded as input-handling
observations, not confirmed SQL injection or XSS vulnerabilities.
Further validation would require inspecting the complete response bodies
and testing the rendered browser context in the local lab.

### O-04 -- Postman-Token is not the authentication bearer token

The Burp screenshot labelled "Missing Postman Token" shows a login
request without the `Postman-Token` header that still succeeds. This
header is separate from the application's bearer authentication token.
The result does not demonstrate that authenticated basket access works
without a bearer token.

------------------------------------------------------------------------

## 6. Overall result

  -----------------------------------------------------------------------
  Area                                Result
  ----------------------------------- -----------------------------------
  Local lab and API setup             Completed

  Postman login and environment       Successful
  scripting                           

  Valid and invalid login handling    Tested

  Current-user endpoint               Tested; unauthenticated response
                                      needs verification

  Own basket retrieval                Successful

  Cross-user basket authorization     **Failed -- confirmed IDOR/BOLA**

  Search input handling               Tested; no confirmed SQLi/XSS

  Invalid endpoint handling           HTML fallback observed

  Burp Proxy capture                  Successful

  Burp Repeater validation            Successful
  -----------------------------------------------------------------------

**Conclusion:** The assessment successfully validated the authentication
workflow and demonstrated a confirmed object-level authorization
weakness in basket retrieval. The primary remediation priority is to
enforce basket ownership checks on the server side. Search input tests
and error-handling observations should remain documented as observations
until additional evidence establishes security impact.

------------------------------------------------------------------------

## 7. Evidence index

The screenshots referenced above should be stored in the project's
`04-Evidence` directory. Preserve the original filenames so the
references in this report remain valid.

**Important:** The screenshots include authentication material and
account information in some views. Before publishing the repository,
redact bearer tokens, passwords, session identifiers, and personal
account identifiers from the evidence images. Never include the actual
token value in this Markdown report.
