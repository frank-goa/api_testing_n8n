# Quick Start: Import n8n Workflow

## How to Import the Workflow

### Method 1: Import JSON File (Recommended)

1. **Open n8n:**
   - Go to http://localhost:5678

2. **Create New Workflow:**
   - Click "+ New" → "Workflow"

3. **Import Workflow:**
   - Click "Menu" (3 dots) → "Import from file"
   - Select `N8N_WORKFLOW.json` from this directory
   - Click "Open"

4. **Save Workflow:**
   - Click "Save" (Ctrl+S)
   - Name: "Student API Automation"

---

## Manual Setup (If Import Fails)

If you prefer to build the workflow manually, follow these steps:

### 1. Create Nodes

**Node 1: Trigger**
- Type: Manual Trigger
- Position: Left side

**Node 2: Health Check**
- Type: HTTP Request
- Method: GET
- URL: `http://localhost:3000/health`
- Headers: `Content-Type: application/json`

**Node 3: Get JWT Token**
- Type: HTTP Request
- Method: POST
- URL: `http://localhost:3000/auth/login`
- Headers: `Content-Type: application/json`
- Body:
  ```json
  {
    "username": "admin",
    "password": "password123"
  }
  ```

**Node 4-8: CRUD Operations**
- Follow the guide in `N8N_AUTOMATION_GUIDE.md`

**Node 9: AI Analysis**
- Type: HTTP Request
- Method: POST
- URL: `http://127.0.0.1:1234/v1/chat/completions`
- (See guide for full details)

**Node 10: Compile Results**
- Type: Set
- Create a JSON object with all test results

**Node 11: Save Report**
- Type: Write Local File
- Save to: `/Users/frank/Documents/Postman_Project/API/reports/`

### 2. Connect Nodes

Drag connections between nodes in this order:
```
Trigger → Health Check → Get JWT Token → Get All Students → Create Student
→ Get Student by ID → Update Student → Delete Student → AI Analysis
→ Compile Results → Save Report
```

### 3. Save & Test

- Click "Save"
- Click "Execute Workflow"
- Check node outputs

---

## Running the Workflow

### Execute Manually

1. Open the workflow in n8n
2. Click "Execute Workflow" button (top right)
3. Monitor the execution in the "Executions" panel
4. View results in each node's output panel

### Execute on Schedule

1. Click on "Trigger" node
2. Change type from "Manual" to "Schedule"
3. Set frequency:
   - Every hour
   - Every day (specific time)
   - Every week
   - Custom cron expression
4. Click "Save"
5. Workflow will run automatically

### Example: Run Daily at 9 AM

1. Trigger node → Schedule type
2. Trigger on: "Specific time"
3. Time: "09:00"
4. Days: Select all or specific days

---

## Monitoring Test Results

### View Results in n8n UI

1. **Execution History:**
   - Click "Executions" tab
   - See all past runs with timestamps

2. **View Detailed Output:**
   - Click on an execution
   - Click each node to see input/output

3. **Check Generated Reports:**
   - Reports saved to: `reports/n8n_test_report_YYYY-MM-DD.json`
   - Open with any text editor or JSON viewer

### Test Report Structure

```json
{
  "timestamp": "2025-12-05T14:30:00.000Z",
  "healthCheck": {
    "status": "ok",
    "timestamp": "..."
  },
  "studentCount": 5,
  "studentCreated": {
    "id": 1,
    "name": "Test Student",
    "email": "test@example.com"
  },
  "studentUpdated": { ... },
  "deleteStatus": true,
  "aiAnalysis": "Test Summary from LM Studio..."
}
```

---

## Troubleshooting

### Error: "Cannot reach http://localhost:3000"
- ✅ Start your Student API: `npm start` in API directory
- ✅ Verify: `curl http://localhost:3000/health`

### Error: "Cannot reach http://127.0.0.1:1234"
- ✅ Start LM Studio
- ✅ Load a model (Llama 2 or Mistral)
- ✅ Start API server in LM Studio
- ✅ Verify: `curl http://127.0.0.1:1234/v1/models`

### Error: "Invalid JWT Token"
- ✅ Check auth credentials in "Get JWT Token" node
- ✅ Verify username/password in your server config
- ✅ Check token expiration (add refresh logic if needed)

### Workflow Stops at a Node
- ✅ Click that node to see error details
- ✅ Check URL syntax and parameters
- ✅ Verify API is responding with correct format
- ✅ Add error handling with "If" nodes

---

## Advanced Features

### Add Error Handling

After each HTTP Request node, add:
- Type: "If"
- Condition: `$json.status == 200` or similar
- True branch: Continue to next step
- False branch: Send notification or stop

### Add Notifications

Between steps, add:
- Type: "Slack" (if using Slack)
- Send message: "Test Step X completed successfully"
- Or use "Email" for email notifications

### Add Conditional Logic

Use "If" nodes to:
- Skip steps based on previous results
- Retry failed requests
- Route based on response type

---

## Integration with Postman Collection

You can also run the full Postman collection and import results:

```bash
cd /Users/frank/Documents/Postman_Project/API
npm run test:newman
```

Then in n8n:
1. Add "Read Local File" node
2. Read: `reports/report.json`
3. Use results in subsequent steps
4. Compare n8n results with Postman results

---

## Next Steps

1. ✅ Import the workflow
2. ✅ Verify API and LM Studio are running
3. ✅ Execute the workflow manually
4. ✅ Check the generated report
5. ✅ Schedule for automated runs
6. ✅ Add error handling and notifications
7. ✅ Integrate with your CI/CD pipeline

---

## Support & Debugging

### Enable Debug Mode

1. Click "Settings" (gear icon)
2. Check "Debug"
3. Re-run workflow
4. View detailed logs in browser console (F12)

### View Raw Requests

1. Open browser Developer Console (F12)
2. Network tab shows all HTTP requests
3. See request/response headers and bodies

### Export Workflow Results

1. Click "Executions" tab
2. Click export icon (↓)
3. Download execution details as JSON

---

## Contact & Resources

- n8n Documentation: https://docs.n8n.io/
- LM Studio API: http://127.0.0.1:1234/v1/docs
- Postman Collection: `API_postman_collection.json`
- API Documentation: `docs/API.md`

Happy testing! 🚀
