# N8N API Automation Workflow Guide

This guide demonstrates how to create an n8n workflow to automate testing of the Student API using the Postman collection.

## Prerequisites
- n8n running (http://localhost:5678)
- Student API running (http://localhost:3000)
- LM Studio running with Llama 2 model (http://127.0.0.1:1234)

---

## Workflow Overview

The automation workflow will:
1. **Test Health Endpoint** - Verify API is running
2. **Authenticate** - Obtain JWT token
3. **Perform CRUD Operations** - Create, Read, Update, Delete students
4. **Generate Test Report** - Use LM Studio to analyze results
5. **Store Results** - Save test outcomes

---

## Step-by-Step Workflow Setup

### Step 1: Create Workflow Trigger

**Node: Trigger**
- Type: `Manual Trigger` (for testing) or `Schedule Trigger` (for automated runs)
- Click "Execute Workflow" to start testing

---

### Step 2: Test Health Endpoint

**Node: HTTP Request - Health Check**
- **Method:** GET
- **URL:** `http://localhost:3000/health`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json"
  }
  ```

**Expected Output:**
```json
{
  "status": "ok",
  "timestamp": "2025-12-05T12:00:00.000Z"
}
```

---

### Step 3: Authenticate & Get JWT Token

**Node: HTTP Request - Get JWT Token**
- **Method:** POST
- **URL:** `http://localhost:3000/auth/login`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json"
  }
  ```
- **Send Body:** ON
  ```json
  {
    "username": "admin",
    "password": "password123"
  }
  ```

**Expected Output:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Save Token:** Extract the token for next requests
- Use Expression: `{{ $json.token }}`

---

### Step 4: Get All Students (Public Endpoint)

**Node: HTTP Request - Get All Students**
- **Method:** GET
- **URL:** `http://localhost:3000/students`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json"
  }
  ```

**Assertion:** Verify status 200 and response structure

---

### Step 5: Create a New Student (Protected)

**Node: HTTP Request - Create Student**
- **Method:** POST
- **URL:** `http://localhost:3000/students`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json",
    "Authorization": "Bearer {{ $node['Get JWT Token'].json.token }}"
  }
  ```
- **Send Body:** ON
  ```json
  {
    "name": "John Doe",
    "age": 20,
    "email": "john@example.com",
    "isActive": true
  }
  ```

**Save Student ID:** Extract for next operations
- Use Expression: `{{ $json.data.id }}`

---

### Step 6: Get Single Student

**Node: HTTP Request - Get Student by ID**
- **Method:** GET
- **URL:** `http://localhost:3000/students/{{ $node['Create Student'].json.data.id }}`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json"
  }
  ```

---

### Step 7: Update Student

**Node: HTTP Request - Update Student**
- **Method:** PUT
- **URL:** `http://localhost:3000/students/{{ $node['Get Student by ID'].json.id }}`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json",
    "Authorization": "Bearer {{ $node['Get JWT Token'].json.token }}"
  }
  ```
- **Send Body:** ON
  ```json
  {
    "name": "John Updated",
    "age": 21,
    "email": "john.updated@example.com",
    "isActive": true
  }
  ```

---

### Step 8: Delete Student

**Node: HTTP Request - Delete Student**
- **Method:** DELETE
- **URL:** `http://localhost:3000/students/{{ $node['Get Student by ID'].json.id }}`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json",
    "Authorization": "Bearer {{ $node['Get JWT Token'].json.token }}"
  }
  ```

---

### Step 9: Generate Test Report with LM Studio

**Node: HTTP Request - Analyze Test Results**
- **Method:** POST
- **URL:** `http://127.0.0.1:1234/v1/chat/completions`
- **Send Headers:** ON
  ```json
  {
    "Content-Type": "application/json",
    "Authorization": "Bearer test"
  }
  ```
- **Send Body:** ON
  ```json
  {
    "model": "llama-2-7b-chat",
    "messages": [
      {
        "role": "user",
        "content": "Generate a test report summary for the following API test results: Health check: OK, Created student with ID: {{ $node['Create Student'].json.data.id }}, Updated successfully, Deleted successfully. Provide a brief summary and recommendations."
      }
    ]
  }
  ```

---

### Step 10: Store Results (Optional)

**Node: Set - Test Report**
- Create a JSON object with all test results
- Include timestamps, status codes, and LM Studio analysis

**Node: Write File** (Optional)
- Save results to `reports/n8n_test_report_{{ $now.toISO() }}.json`

---

## Connection Flow Diagram

```
Trigger (Manual/Schedule)
    ↓
Health Check ✓
    ↓
Get JWT Token ✓
    ↓
Get All Students ✓
    ↓
Create Student ✓
    ↓
Get Single Student ✓
    ↓
Update Student ✓
    ↓
Delete Student ✓
    ↓
Analyze Results (LM Studio) ✓
    ↓
Store/Report Results ✓
```

---

## Testing the Workflow

1. **Manual Testing:**
   - Click "Execute Workflow" in n8n UI
   - Check output for each node
   - Verify API responses match expectations

2. **Scheduled Testing:**
   - Change trigger to "Schedule Trigger"
   - Set interval (e.g., hourly, daily)
   - n8n will automatically run tests

3. **Error Handling:**
   - Add `If` nodes to check response status
   - Create alternative branches for failures
   - Send notifications on errors

---

## Advanced: Error Handling Example

**Node: If - Check Status**
```
Condition: $json.status == 200
  ↓
True Branch: Continue to next test
  ↓
False Branch: Send notification or stop
```

---

## Postman Collection Integration

You can also run the Postman collection directly:

```bash
newman run "API_postman_collection.json" -e "QA.postman_environment.json" \
  -r htmlextra,json \
  --reporter-htmlextra-export reports/report.html
```

Then import results into n8n for AI analysis.

---

## Tips & Best Practices

1. **Use Variables:** Store tokens, IDs, and URLs in n8n variables
2. **Error Handling:** Always add error branches for failed requests
3. **Logging:** Use Set nodes to log intermediate results
4. **Assertions:** Validate responses before using in next steps
5. **AI Analysis:** Leverage LM Studio to interpret test results

---

## Example: Running Complete Test Suite

See `N8N_WORKFLOW_JSON.json` for a complete, ready-to-import workflow example.

