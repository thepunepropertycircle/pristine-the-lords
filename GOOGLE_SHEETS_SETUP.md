# Google Sheets Data Collection Setup

## Step 1: Create a Google Sheet
1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet
2. Name it **"Pristine The Lords - Leads"**
3. In Row 1, add these headers:
   - A1: `Timestamp`
   - B1: `Source`
   - C1: `Name`
   - D1: `Email`
   - E1: `Country`
   - F1: `Mobile`
   - G1: `WhatsApp Opt-in`
   - H1: `Enquiry Type`
   - I1: `CTA`
   - J1: `Chatbot Choice`

## Step 2: Create the Google Apps Script
1. In your Google Sheet, go to **Extensions > Apps Script**
2. Delete any existing code and paste this:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);
  
  sheet.appendRow([
    new Date().toLocaleString('en-IN', {timeZone: 'Asia/Kolkata'}),
    data.source || '',
    data.name || '',
    data.email || '',
    data.country || 'India',
    data.mobile || '',
    data.whatsapp || '',
    data.enquiry || '',
    data.cta || '',
    data.chatChoice || ''
  ]);
  
  return ContentService
    .createTextOutput(JSON.stringify({status: 'ok'}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Click **Save** (name the project "Lead Collector")
4. Click **Deploy > New deployment**
5. Click the gear icon, select **Web app**
6. Set:
   - Description: `Lead Collector`
   - Execute as: **Me**
   - Who has access: **Anyone**
7. Click **Deploy**
8. Click **Authorize access** and allow permissions
9. **Copy the Web app URL** (it looks like `https://script.google.com/macros/s/AKfyc.../exec`)

## Step 3: Add the URL to your website
1. Open `index.html`
2. Find this line near the top of the script section:
   ```javascript
   var SHEET_URL='';
   ```
3. Paste your Web app URL between the quotes:
   ```javascript
   var SHEET_URL='https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec';
   ```

## How it works
- **Sidebar form** ("Get The Best Quote") → logs to sheet with source "Sidebar Form"
- **Modal popup** (Download Brochure, Price Sheet, etc.) → logs with the specific enquiry type
- **Chatbot** (phone number + name) → logs with source "Chatbot" and the user's choice path

All data goes to one Google Sheet. Free, unlimited, no cost per submission.
