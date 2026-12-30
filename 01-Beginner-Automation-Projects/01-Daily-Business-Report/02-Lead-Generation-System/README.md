
<h1 align="center">Automated Lead Generation System</h1>


<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-EA4B71?logo=n8n&logoColor=white">
  <img src="https://img.shields.io/badge/Project-02-orange">
  <img src="https://img.shields.io/badge/Google%20Sheets-Integrated-34A853?logo=googlesheets&logoColor=white">
  <img src="https://img.shields.io/badge/Gmail-Integrated-EA4335?logo=gmail&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Completed-success">
<p>


### Automated Lead Collection, Validation & Email Notification

A practical n8n automation system that collects customer leads through Webhooks, validates data, prevents duplicate entries, stores leads in Google Sheets, and sends automated Gmail notifications.

---

## 🎯 Key Features

- Webhook-based lead collection.
- Automatic lead data formatting and validation.
- Duplicate lead detection using email.
- Valid leads stored in Google Sheets.
- Invalid leads stored separately.
- Automatic lead categorization.
- Gmail notifications for new valid leads.
- Professional HTML table email format.

---

## 🏗️ Workflow Architecture

```text
               Incoming Lead
                     |
                     v
               Webhook Trigger
                     |
                     v
               Format Lead Data
                     |
                     v
                Validate Lead
                     |
              +------+------+
              |             |
            True          False
              |             |
              v             v
       Get Row(s)       Mark Invalid Lead
        in Sheet             |
              |              v
              v        Append Row in
      Check Duplicate     Invalid_Leads
           Lead
              |
         +----+----+
         |         |
        True     False
         |         |
      Ignored      v
                Append Row
                 in Leads
                    |
                    v
              Gmail Notification
```

---

## 🛠️ Technologies

- n8n Workflow Automation
- Webhooks (HTTP POST)
- REST APIs
- JSON & JavaScript Expressions
- Google Sheets API
- Gmail Integration
- OAuth2 Authentication
- HTML Email

---

## 📊 Google Sheets Structure

**Leads:** Stores valid and unique customer records.

| Column       | Description    |
| ------------ | -------------- |
| name         | Customer name  |
| email        | Customer email |
| phone        | Phone number   |
| source       | Lead source    |
| leadStatus   | New            |
| leadCategory | New            |

**Invalid_Leads:** Stores rejected customer records.

| Column       | Description    |
| ------------ | -------------- |
| name         | Customer name  |
| email        | Customer email |
| phone        | Phone number   |
| source       | Lead source    |
| leadCategory | Invalid        |
| leadStatus   | Rejected       |

---

## 📧 Gmail Notifications

When a new valid lead is saved, Gmail automatically sends an administrator notification containing:

- Customer name
- Email and phone
- Lead source
- Lead category and status

Customer information is displayed in an HTML table.

---

## 🧪 Testing Results

| Test Scenario             | Result   |
| ------------------------- | -------- |
| Valid lead submission     | ✅ Passed |
| Invalid lead validation   | ✅ Passed |
| Duplicate lead detection  | ✅ Passed |
| Google Sheets integration | ✅ Passed |
| Invalid lead logging      | ✅ Passed |
| Gmail notification        | ✅ Passed |
| HTML email formatting     | ✅ Passed |

---

## 🚀 Setup

1. Install Docker Desktop and run n8n.
2. Import the workflow JSON when available.
3. Configure Google Sheets and Gmail OAuth2 credentials.
4. Create `Leads` and `Invalid_Leads` sheets.
5. Configure the Webhook URL in your application.
6. Send a test POST request and verify the results.

**Security:** Never upload API keys, OAuth tokens, passwords, or private customer data to GitHub. Review workflow exports before publishing.

---

## 🎓 Skills Demonstrated

- Webhook and API integration
- JSON data mapping
- Data validation
- Duplicate prevention
- Google Sheets automation
- Gmail automation
- HTML email formatting
- Workflow testing and debugging

---

## 👨‍💻 Author

**Muhammad Tayyab**

BS Computer Science | Artificial Intelligence

[GitHub Profile](https://github.com/tayyabkhan-dev)

---

<h3 align="center">   Learning by Building. Automating Real Businesses. Growing with n8n. </h3>
