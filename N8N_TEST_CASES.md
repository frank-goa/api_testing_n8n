# n8n Test Case Scenarios

This document outlines specific test cases you can implement in your n8n workflow.

---

## 📋 Test Suite 1: Happy Path (All Success Cases)

### TC1.1: Health Check - Success
```
Given: API server is running
When: GET /health
Then: 
  - Status: 200
  - Response contains: { status: "ok", timestamp: "..." }
```

### TC1.2: List All Students - Success
```
Given: API server is running
When: GET /students
Then:
  - Status: 200
  - Response contains: { count: number, data: [...] }
  - Data is array of student objects
```

### TC1.3: Create Student - Success
```
Given: JWT token obtained
When: POST /students with valid body:
  {
    "name": "John Doe",
    "age": 20,
    "email": "john@example.com",
    "isActive": true
  }
Then:
  - Status: 201
  - Response contains created student with ID
  - Student appears in GET /students
```

### TC1.4: Get Single Student - Success
```
Given: Student with ID exists
When: GET /students/{id}
Then:
  - Status: 200
  - Response contains all student properties
```

### TC1.5: Update Student - Success
```
Given: JWT token obtained, student exists
When: PUT /students/{id} with updated data
Then:
  - Status: 200
  - Response shows updated fields
  - Changes persisted (verify with GET)
```

### TC1.6: Delete Student - Success
```
Given: JWT token obtained, student exists
When: DELETE /students/{id}
Then:
  - Status: 200
  - Student no longer appears in GET /students
```

---

## ❌ Test Suite 2: Error Cases

### TC2.1: Get Student - Not Found
```
Given: No student with ID 999999 exists
When: GET /students/999999
Then:
  - Status: 404
  - Response: { error: "Student with id 999999 not found" }
```

### TC2.2: Create Student - Missing Required Field
```
Given: JWT token obtained
When: POST /students without "name" field
Then:
  - Status: 400
  - Response contains validation error
  - Message indicates "name is required"
```

### TC2.3: Create Student - Invalid Age
```
Given: JWT token obtained
When: POST /students with:
  {
    "name": "John",
    "age": -5,
    "email": "john@example.com",
    "isActive": true
  }
Then:
  - Status: 400
  - Response: { error: "age must be positive" }
```

### TC2.4: Create Student - Duplicate Email
```
Given: JWT token, student with email exists
When: POST /students with same email
Then:
  - Status: 409
  - Response: { error: "Student with this email already exists" }
```

### TC2.5: Protected Endpoint - Missing JWT
```
Given: No JWT token
When: POST /students (any request to protected endpoint)
Then:
  - Status: 401
  - Response: { error: "Missing Authorization header" }
```

### TC2.6: Protected Endpoint - Invalid JWT Format
```
Given: Invalid authorization header
When: POST /students with "Authorization: InvalidToken"
Then:
  - Status: 401
  - Response: { error: "Invalid Authorization header format" }
```

---

## 🔐 Test Suite 3: Authentication & Security

### TC3.1: Login - Valid Credentials
```
When: POST /auth/login with correct credentials
Then:
  - Status: 200
  - Response contains valid JWT token
  - Token can be used for protected endpoints
```

### TC3.2: Login - Invalid Credentials
```
When: POST /auth/login with wrong password
Then:
  - Status: 401
  - Response: { error: "Invalid credentials" }
```

### TC3.3: Token Expiration
```
When: Wait for token to expire (if configured)
Then:
  - Subsequent requests with old token fail
  - Status: 401
```

### TC3.4: JWT Verification
```
Given: Valid JWT token
When: Decode and verify token
Then:
  - Token has correct signature
  - Includes username/user ID
  - Has valid expiration time
```

---

## 🔄 Test Suite 4: Data Consistency

### TC4.1: Create-Read Consistency
```
When: Create student then GET
Then: Retrieved data matches created data
```

### TC4.2: Create-Update-Read Consistency
```
When: Create → Update → Get
Then: Retrieved data reflects all updates
```

### TC4.3: Delete Consistency
```
When: Create → Delete → Get
Then: GET returns 404 (student removed)
```

### TC4.4: Concurrent Operations
```
When: Create 5 students simultaneously
Then:
  - All requests succeed
  - All students appear in list
  - No data loss or conflicts
```

---

## ⚡ Test Suite 5: Performance & Load

### TC5.1: Response Time - GET All Students
```
When: GET /students
Then: Response time < 1000ms
```

### TC5.2: Response Time - Create Student
```
When: POST /students
Then: Response time < 1500ms
```

### TC5.3: Concurrent Load - 10 Simultaneous Requests
```
When: Send 10 concurrent POST requests
Then:
  - All succeed
  - Response time < 2000ms each
  - Success rate: 100%
```

### TC5.4: Concurrent Load - 50 Simultaneous Requests
```
When: Send 50 concurrent GET requests
Then:
  - Success rate > 95%
  - Server doesn't crash
  - No data corruption
```

---

## 🔍 Test Suite 6: Edge Cases

### TC6.1: Empty String Name
```
When: POST /students with name: ""
Then:
  - Status: 400
  - Error indicates invalid name
```

### TC6.2: Special Characters in Email
```
When: POST /students with email containing special chars
Then:
  - Depends on validation rules
  - Should validate email format
```

### TC6.3: Very Long Student Name
```
When: POST /students with name: (1000 chars)
Then:
  - Either accepts or returns validation error
  - No crash or truncation without notice
```

### TC6.4: Age Edge Cases
```
Test cases:
  - age: 0 → Should fail (positive required)
  - age: 1 → Should succeed
  - age: 150 → Should succeed (or error with reason)
  - age: 999999 → Should fail (if max age validation)
```

### TC6.5: Special Characters in Name
```
When: POST /students with name: "Jean-Pierre O'Brien"
Then:
  - Should accept and preserve
  - GET should return exact same string
```

---

## 📊 Test Suite 7: Validation & Constraints

### TC7.1: Email Format Validation
```
Test cases:
  ✓ valid@example.com → Accept
  ✓ user+tag@domain.co.uk → Accept
  ✗ invalidemail → Reject
  ✗ user@.com → Reject
  ✗ @example.com → Reject
```

### TC7.2: Boolean Validation
```
When: POST with isActive as:
  ✓ true → Accept
  ✓ false → Accept
  ✗ "true" (string) → Reject or accept?
  ✗ 1 (number) → Reject or accept?
  ✗ null → Reject
```

### TC7.3: Type Validation
```
Test cases:
  - name: 123 (number) → Reject
  - age: "20" (string) → Reject or parse?
  - email: null → Reject
  - isActive: {} (object) → Reject
```

---

## 🛡️ Test Suite 8: Input Sanitization

### TC8.1: SQL Injection Attempt
```
When: POST with name: "' OR '1'='1"
Then:
  - Should be treated as literal string
  - No SQL errors
  - No data exposed
```

### TC8.2: XSS Attempt in Name
```
When: POST with name: "<script>alert('xss')</script>"
Then:
  - Should be treated as literal string
  - GET returns escaped/safe version
  - No JavaScript execution
```

### TC8.3: Very Large Payload
```
When: POST with 10MB body
Then:
  - Either accepted or rejected gracefully
  - No crash or timeout
  - Appropriate error message
```

---

## 🔔 Test Suite 9: HTTP Methods

### TC9.1: Wrong Method - GET Instead of POST
```
When: GET /students (when should be POST for creation)
Then:
  - Status: 405 Method Not Allowed
  OR returns list instead of error
```

### TC9.2: Wrong Method - POST Instead of DELETE
```
When: POST /students/{id} (when should be DELETE)
Then:
  - Status: 405 Method Not Allowed
  OR creates new student instead
```

---

## 📈 Test Suite 10: Regression Tests

### TR10.1: Recent Fixes Still Work
```
- Test bug fix from last sprint
- Verify bug is still fixed
- Ensure no regression
```

### TR10.2: Backward Compatibility
```
When: Using old API format/parameters
Then: Still works or graceful deprecation
```

---

## 🎯 n8n Workflow - Automated Test Cases

### How to Implement in n8n

Each test case becomes:

```
[If] Condition for test
  ├→ [HTTP Request] Send API request
  ├→ [Set] Validate response
  ├→ [If] Check assertion
  ├→ [Set] Mark PASS/FAIL
  └→ [Append to Report]
```

### Example: TC1.1 Implementation

```
Trigger
  ↓
HTTP Request: GET /health
  ↓
[If] Status == 200?
  ├→ True: Set "test_health_check: PASS"
  └→ False: Set "test_health_check: FAIL: {{ $json.error }}"
  ↓
Continue to next test
```

### Example: TC2.1 Implementation

```
HTTP Request: GET /students/999999
  ↓
[If] Status == 404?
  ├→ True:
  │   [If] Response.error == "not found"?
  │     ├→ True: Set "test_not_found: PASS"
  │     └→ False: Set "test_not_found: FAIL: Wrong error message"
  └→ False: Set "test_not_found: FAIL: Status {{ $json.status }}"
```

---

## 📊 Test Metrics to Track

For each test run, measure:

```json
{
  "timestamp": "2025-12-05T14:30:00Z",
  "totalTests": 50,
  "passed": 48,
  "failed": 2,
  "successRate": 96,
  "avgResponseTime": 245,
  "slowestEndpoint": "POST /students (523ms)",
  "failedTests": [
    {
      "testCase": "TC6.1",
      "name": "Empty String Name",
      "error": "Status 400 expected, got 201"
    },
    {
      "testCase": "TC5.4",
      "name": "50 Concurrent Requests",
      "error": "5 requests failed"
    }
  ]
}
```

---

## 🚀 Running Test Suites

### Run All Tests
- Execute complete workflow

### Run Specific Suite
- Use conditional branching in n8n
- Skip non-relevant tests

### Run Performance Tests Only
- Separate workflow for load testing
- Don't mix with functional tests

### Run Nightly
- Schedule workflow for 2 AM
- Generate daily report
- Alert if failures

---

## 💾 Test Data Sets

### Happy Path Data
```javascript
{
  "name": "Alice Johnson",
  "age": 19,
  "email": "alice@example.com",
  "isActive": true
}
```

### Edge Case Data
```javascript
{
  "name": "Jean-Pierre O'Brien-Smith",
  "age": 1,
  "email": "very.long.email.address@sub.domain.example.co.uk",
  "isActive": false
}
```

### Invalid Data
```javascript
{
  "name": "",
  "age": -5,
  "email": "not-an-email",
  "isActive": "yes"
}
```

---

## ✅ Test Execution Checklist

- [ ] All services running
- [ ] Workflow imported
- [ ] Test data prepared
- [ ] Run all test suites
- [ ] Review results
- [ ] Generate report
- [ ] Check AI analysis
- [ ] Save report

---

**Total Test Cases: 50+**
**Estimated Run Time: 5-10 minutes**
**Recommended Frequency: Daily (automated)**

