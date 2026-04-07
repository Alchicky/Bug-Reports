# Bug-Reports
## 💰 Ksak Bug Reports

| ID | Title | Steps to Reproduce | Expected Result | Actual Result | Status | Severity | Notes |
|----|-------|-----------------|----------------|---------------|--------|---------|-------|
| BUG_KSAK_001 | Future date transaction not displayed | 1. Open "Add Transaction"<br>2. Enter amount: 100 USD<br>3. Enter description: "Taxi"<br>4. Select future date: 2026-09-01<br>5. Click "Save Transaction" | Transaction appears in expense list | Transaction does not appear in the expense list | Open | High | Affects balance display, critical functionality |
| BUG_KSAK_002 | Negative amount allowed | 1. Click "Add Transaction"<br>2. Enter amount: -50<br>3. Click Save | System shows validation error | Transaction is saved with negative amount | Open | Medium | Could cause incorrect balance calculations |
| BUG_KSAK_003 | Expense title truncation | 1. Add expense with title over 50 characters<br>2. Save transaction | Full title is displayed in list | Title is truncated with "..." | Open | Low | Minor UI issue, affects readability only |

## 🏋️‍♀️ Leanzer Bug Reports

| ID | Title | Steps to Reproduce | Expected Result | Actual Result | Status | Severity | Notes |
|----|-------|-----------------|----------------|---------------|--------|---------|-------|
| BUG_LEAN_001 | Height unit not converted | 1. Go to Settings<br>2. Change unit system from Metric to Imperial<br>3. Navigate to Profile | Height is displayed in ft/in | Height is still displayed in cm | Open | High | Unit conversion broken, affects multiple calculations |
| BUG_LEAN_002 | Supplement not saved with empty optional fields | 1. Go to "Supplements" section<br>2. Click "Add Supplement"<br>3. Leave optional fields empty<br>4. Click Save | Supplement is saved successfully | Supplement is not saved | Open | Medium | Optional field handling issue, affects usability |
| BUG_LEAN_003 | Upload invalid profile picture accepted | 1. Go to Profile<br>2. Click "Upload Photo"<br>3. Select unsupported file (PDF)<br>4. Click Upload | App shows error | PDF is uploaded successfully | Open | Medium | Validation missing, could cause display errors |
