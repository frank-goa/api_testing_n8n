# Advanced n8n Workflow Examples

This guide provides advanced patterns for your Student API automation workflow.

---

## Example 1: Error Handling & Retry Logic

### Scenario: Retry failed requests 3 times

```
HTTP Request (Create Student)
    ↓
[If] Response Status == 200?
    ├→ True: Continue to next step
    └→ False: Add Retry Counter
        ↓
    [If] Retry Count < 3?
        ├→ True: Wait 2 seconds → Retry HTTP Request
        └→ False: Send Error Notification
```

**Implementation in n8n:**

1. **Node: Create Student** (HTTP Request)
   - Method: POST
   - URL: `http://localhost:3000/students`
   - Send Headers & Body (as before)

2. **Node: Check Status** (If)
   - Condition: `{{ $json.status == 201 || $json.data }}`
   - True branch → Continue
   - False branch → Error branch

3. **Node: Error Handler** (Set)
   - Create variable: `{{ { "error": $json, "retryCount": 0 } }}`

4. **Node: Wait** (Wait)
   - Time: 2 seconds

5. **Node: Retry Check** (If)
   - Condition: `{{ $node.Error Handler.json.retryCount < 3 }}`
   - True → Loop back to Create Student
   - False → Send Notification

---

## Example 2: Conditional Test Flow

### Scenario: Skip tests if API is down

```
Health Check
    ↓
[If] API Healthy?
    ├→ True: Run full test suite
    └→ False: Send Alert & Stop
```

**Implementation:**

```n8n-expressions
// In "If" node condition:
{{ $node['Health Check'].json.status === 'ok' }}

// If true: Connect to next test nodes
// If false: Connect to "Send Notification" node
```

---

## Example 3: Test Data Generation

### Create Multiple Students & Test

```
Loop Over Test Data Array
    ├→ Student 1: Create, Read, Update, Delete
    ├→ Student 2: Create, Read, Update, Delete
    └→ Student 3: Create, Read, Update, Delete
        ↓
    Compile Results for All
```

**Implementation:**

```javascript
// Node: Set - Generate Test Data
{
  "testStudents": [
    {
      "name": "Alice Johnson",
      "age": 19,
      "email": "alice@example.com",
      "isActive": true
    },
    {
      "name": "Bob Smith",
      "age": 20,
      "email": "bob@example.com",
      "isActive": true
    },
    {
      "name": "Charlie Brown",
      "age": 21,
      "email": "charlie@example.com",
      "isActive": false
    }
  ]
}

// Node: Loop Over Items
// Input: {{ $node['Set Test Data'].json.testStudents }}
// For each item, run HTTP Request nodes with:
// Body: {{ $item.json }}
```

---

## Example 4: Performance Testing

### Scenario: Measure response times

```
Record Start Time
    ↓
Execute Request
    ↓
Record End Time
    ↓
Calculate Duration
    ↓
[If] Duration > Threshold?
    ├→ True: Log Performance Warning
    └→ False: Log Success
```

**Implementation:**

```n8n-expressions
// Node 1: Set Start Time
{
  "startTime": "{{ Date.now() }}"
}

// Node 2: HTTP Request
// (Your API call)

// Node 3: Calculate Duration
{
  "endTime": "{{ Date.now() }}",
  "duration_ms": "{{ $node['Set End Time'].json.endTime - $node['Set Start Time'].json.startTime }}",
  "status": "{{ $node['HTTP Request'].json.status }}"
}

// Node 4: Performance Check
// Condition: {{ $node['Calculate Duration'].json.duration_ms > 1000 }}
// (Alert if response takes more than 1 second)
```

---

## Example 5: Data Validation

### Verify API responses match expected schema

```
API Response
    ↓
Validate Schema
    ├→ Valid: Continue
    └→ Invalid: Log Error & Send Alert
```

**Implementation:**

```javascript
// Node: Validate Response
// Add after each HTTP Request

// Example: Validate Student Object
{
  "isValid": true,
  "errors": [],
  "checks": {
    "hasId": $json.data.id !== undefined,
    "hasName": $json.data.name && typeof $json.data.name === 'string',
    "hasAge": $json.data.age && $json.data.age > 0,
    "hasEmail": $json.data.email && $json.data.email.includes('@'),
    "hasIsActive": typeof $json.data.isActive === 'boolean'
  }
}

// If any check is false, set isValid = false
```

---

## Example 6: AI-Powered Test Analysis

### Use LM Studio for intelligent test insights

```
Run All Tests
    ↓
Collect Results
    ↓
Send to LM Studio with Custom Prompts
    ├→ Prompt 1: Summarize results
    ├→ Prompt 2: Identify patterns
    ├→ Prompt 3: Suggest improvements
    └→ Prompt 4: Generate recommendations
        ↓
    Compile AI Report
```

**Implementation:**

```bash
# Prompt 1: Test Summary
"Summarize these API test results in 2-3 sentences: {{ JSON.stringify($node['Compile Results'].json) }}"

# Prompt 2: Performance Analysis
"Analyze the performance metrics and identify slow endpoints: 
- Health Check: {{ $node['Health Check'].json.duration }}ms
- Create Student: {{ $node['Create Student'].json.duration }}ms
- Get All Students: {{ $node['Get All Students'].json.duration }}ms"

# Prompt 3: Error Analysis
"These API calls had errors: {{ JSON.stringify($node['Error Log'].json) }}. What might be the root causes?"

# Prompt 4: Recommendations
"Based on these test results, suggest 3 improvements for API reliability: {{ JSON.stringify($node['All Results'].json) }}"
```

---

## Example 7: Scheduled Daily Reports

### Automated daily test run with email summary

```
Schedule Trigger (9:00 AM Daily)
    ↓
Run Test Suite
    ↓
Generate Report
    ↓
Create Email Body (with LM Studio summary)
    ↓
Send Email Notification
```

**Implementation:**

1. **Trigger:** Schedule Trigger
   - Type: "Specific time"
   - Time: 09:00
   - Days: Monday-Friday

2. **Email Node:**
   ```
   To: team@example.com
   Subject: Daily API Test Report - {{ $now.toISO().split('T')[0] }}
   Body: 
   
   Test Results Summary:
   - Health Check: {{ $node['Health Check'].json.status }}
   - Tests Passed: {{ $node['Compile Results'].json.passed }}
   - Tests Failed: {{ $node['Compile Results'].json.failed }}
   
   AI Analysis:
   {{ $node['AI Analysis'].json.choices[0].message.content }}
   
   Full Report: [Link to saved report]
   ```

---

## Example 8: Slack Notifications

### Real-time test alerts via Slack

```
Test Step Completes
    ├→ If Success: Post "✅ Test passed" to Slack
    └→ If Failure: Post "❌ Test failed: [error]" to Slack
```

**Implementation:**

1. **Add Slack Node after each test**
   - Type: Slack
   - Channel: #api-testing
   - Message:
   ```
   Test: {{ $node['Previous Node'].name }}
   Status: {{ $json.status === 200 ? '✅ Pass' : '❌ Fail' }}
   Response: {{ JSON.stringify($json) }}
   Timestamp: {{ $now.toISO() }}
   ```

2. **Group Errors:**
   ```
   [If] Status != 200
       ├→ True: Send Slack Alert
       └→ False: Continue
   ```

---

## Example 9: Stress Testing

### Load test the API with concurrent requests

```
Generate 100 requests
    ↓
Send in parallel (10 at a time)
    ↓
Measure success rate
    ↓
Report results
```

**Implementation:**

```javascript
// Node: Generate Requests
{
  "requests": [
    // Create 100 requests
    ...Array.from({length: 100}, (_, i) => ({
      id: i,
      name: `Student ${i}`,
      email: `student${i}@example.com`,
      age: 18 + (i % 20),
      isActive: i % 2 === 0
    }))
  ]
}

// Node: Process in Batches
// Loop with concurrency: 10
// For each batch, send HTTP POST requests

// Node: Analyze Results
{
  "total": 100,
  "successful": $node['Count Successful'].json,
  "failed": $node['Count Failed'].json,
  "successRate": "{{ ($node['Count Successful'].json / 100) * 100 }}%"
}
```

---

## Example 10: Integration with External Services

### Send test results to monitoring service

```
Test Suite Completes
    ↓
Format Results
    ├→ Send to Datadog
    ├→ Send to New Relic
    ├→ Store in Database
    └→ Post to GitHub Issues (if failures)
```

**Implementation Examples:**

```bash
# 1. Datadog Integration
- Type: HTTP Request
- Method: POST
- URL: https://api.datadoghq.com/api/v1/series
- Headers: Authorization: DD-API-KEY xxx
- Body: Metric data with test results

# 2. Create GitHub Issue on Failure
- Type: HTTP Request (GitHub API)
- Method: POST
- URL: https://api.github.com/repos/owner/repo/issues
- Only trigger if tests failed
- Body: 
  {
    "title": "API Test Failure - {{ $now }}",
    "body": "{{ $node['Error Report'].json }}"
  }

# 3. Database Storage
- Type: MySQL / PostgreSQL node
- INSERT test results into test_results table
```

---

## Example 11: Test Report Dashboard

### Aggregate multiple test runs into dashboard

```
Collect All Recent Test Runs
    ↓
Calculate Statistics
    ├→ Success Rate Trend
    ├→ Performance Trends
    ├→ Error Frequency
    └→ Response Time Average
        ↓
    Generate Dashboard HTML
        ↓
    Serve or Export
```

**Implementation:**

```javascript
// Node: Aggregate Results
{
  "period": "last_7_days",
  "totalRuns": 42,
  "successRate": 98.5,
  "avgResponseTime": 245,
  "commonErrors": [
    { "error": "Connection timeout", "count": 3 },
    { "error": "JWT expired", "count": 1 }
  ],
  "tests": [
    { "name": "Health Check", "passRate": 100, "avgTime": 10 },
    { "name": "Create Student", "passRate": 99, "avgTime": 150 },
    { "name": "Get Students", "passRate": 100, "avgTime": 80 }
  ]
}

// Node: Generate HTML Report
// Use template to create interactive dashboard
```

---

## Best Practices

1. **Always add error handling** - Don't let one failure stop entire workflow
2. **Log everything** - Use Set nodes to save state at each step
3. **Use expressions** - Reference previous nodes with `{{ $node['Name'].json }}`
4. **Parameterize URLs** - Use variables instead of hardcoded URLs
5. **Add delays** - Use Wait nodes between requests to avoid rate limiting
6. **Monitor performance** - Track response times and alert on slowness
7. **Test error cases** - Include tests for invalid data, missing auth, etc.
8. **Use CI/CD** - Integrate with GitHub Actions or similar

---

## Useful n8n Expressions

```javascript
// Current timestamp
{{ $now.toISO() }}

// Get node output
{{ $node['Node Name'].json }}
{{ $node['Node Name'].json.fieldName }}

// Array operations
{{ $json.items.length }}
{{ $json.items.filter(x => x.status === 'ok') }}

// String operations
{{ $json.email.toLowerCase() }}
{{ $json.name.includes('test') }}

// Math operations
{{ $json.duration * 1.5 }}
{{ Math.round($json.price * 100) / 100 }}

// Conditionals
{{ $json.status === 200 ? 'Success' : 'Failed' }}

// JSON operations
{{ JSON.stringify($json) }}
{{ JSON.parse($json.rawData) }}
```

---

## Next Steps

1. Choose one advanced pattern that fits your needs
2. Implement it in your workflow
3. Test thoroughly
4. Add error handling
5. Schedule for production use
6. Monitor and iterate

Good luck with your API automation! 🚀
