# 🚀 Daily Task Reminder via Gmail

### **An Intelligent Productivity Assistant**

The **Daily Task Reminder** is a high-performance automation solution designed to manage your daily agenda with zero manual effort. It transforms a standard Google Sheet into a smart personal assistant that identifies pending tasks and delivers personalized reminders to your inbox.

---

## 📸 Workflow Visualization

Below is the architectural map of the automation workflow, featuring a seamless three-step design for maximum reliability:

* **Trigger**: Scheduled daily execution at 05:00 AM.
* **Data Source**: Google Sheets (Search Rows).
* **Delivery**: Gmail (Send an email).

---

## 💎 Core Features

* **🤖 Automated Task Tracking**: Leverages **Make.com** to audit your Google Sheet every morning and identify tasks with a "Today Pending" status.
* **🎨 Professional Communication**: Dispatches formatted reminder emails via **Gmail**, ensuring your daily priorities are never missed.
* **🔄 Closed-Loop Reporting**: Features a **"Update a Row"** logic that automatically marks a task as "Reminded" in your spreadsheet once the email is sent, preventing duplicate notifications.
* **🛡️ Stability & Efficiency**: Designed with a clean modular structure to ensure 100% accuracy in task reporting.

---

## 🛠️ Technical Architecture

1.  **Data Ingestion**: Monitors Google Sheets for specific task statuses.
2.  **Smart Filtering**: Isolates rows where action is required for the current date.
3.  **Automated Dispatch**: Delivers the reminder via Gmail.
4.  **Database Update**: Logs the final status back to Google Sheets to ensure the dashboard is always accurate.

---

## 🎯 Impact

Manual task tracking often leads to human error and forgotten deadlines. This bot ensures that you maintain a professional edge and improved workflow consistency by eliminating the need for manual spreadsheet audits.

---

## 👩‍💻 Contributor

**Ansa Ameen**
* Automation Specialist (n8n, Make.com, & AI Workflows)
