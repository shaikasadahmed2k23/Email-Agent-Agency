# Email Agency Agent 📬

An intelligent email management system that automatically classifies, prioritizes, and digests emails using AI-powered workflows. This system uses Groq's LLaMA 3.3 model to intelligently process emails and keep you focused on what matters.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Workflows](#workflows)
- [Setup & Configuration](#setup--configuration)
- [How It Works](#how-it-works)
- [File Descriptions](#file-descriptions)
- [Technologies Used](#technologies-used)

---

## Overview

The Email Agency Agent is a sophisticated email processing system built on n8n automation platform. It continuously monitors your inbox, classifies incoming emails using AI, and intelligently routes them based on priority and content type. The system can:

- **Automatically classify emails** as spam, useful, or uncertain
- **Extract and identify events** from email content
- **Route high-priority emails** instantly for immediate attention
- **Generate periodic email digests** with prioritized summaries
- **Save detected events** to your Google Calendar
- **Maintain feedback logs** for continuous AI improvement

---

## ✨ Features

### 1. **Intelligent Email Classification**
   - Uses Groq LLaMA 3.3 AI model for email analysis
   - Classifies emails into categories: spam, useful, or unsure
   - Assigns priority levels: high, medium, or low
   - Provides reasoning for each classification

### 2. **Event Detection**
   - Automatically identifies calendar events in emails
   - Extracts event details: title, date, time, and location
   - Saves events directly to Google Calendar

### 3. **Smart Routing**
   - High-priority emails forwarded instantly
   - Medium/Low priority emails queued for digest
   - Unclassified emails returned for user feedback
   - Spam detection with unsubscribe tracking

### 4. **Email Digest**
   - Generates comprehensive HTML email digests every 6 hours
   - Organizes emails by priority level
   - Includes statistics and summaries
   - Beautiful formatted cards with snippets

### 5. **Continuous Learning**
   - User feedback improves AI classification
   - Maintains feedback logs for model refinement
   - Tracks email patterns over time

---

## 📁 Project Structure

```
Email Agency Agent/
├── README.md (This file)
├── 6hrs Digest.json (Workflow configuration)
├── Email Attachment Summarizer via Groq.json (Workflow configuration)
├── 6hrs Digest.pdf (Sample digest output)
├── 6hrs digested mail.pdf (Sample digested emails)
├── Gmail - 📬 Email Digest — 2 emails filtered for you (29 Mar 2026, 6_45 pm IST).html (Sample digest email)
└── Workflow Images/
    ├── Main Workflow.png (Architecture diagram)
    ├── Project Structure.png (System overview)
    ├── Hourly Digest workflow.png (Digest generation flow)
    ├── Hourly Digest sent.png (Sample digest output)
    └── When Unsure - It Asks.png (Feedback request flow)
```

---

## 🔄 Workflows

### Workflow 1: Email Attachment Summarizer via Groq

**Trigger:** Every 15 minutes (original schedule, adjustable)

**Process Flow:**
```
Schedule Trigger 
  ↓
Fetch Unread Emails (Gmail - Last 24 hours)
  ↓
Process Each Email Through AI Classifier
  ↓
Parse & Merge Classification Data
  ↓
Route Based on Classification:
  ├─→ SPAM: Log to spam database
  ├─→ USEFUL: Add to digest queue
  ├─→ HIGH PRIORITY: Forward instantly + Add to digest
  ├─→ EVENT DETECTED: Save to Google Calendar + Add to digest
  └─→ UNSURE: Ask user for feedback
```

**Key Nodes:**
- **Gmail Node**: Fetches unread emails from last 24 hours
- **Groq HTTP Request**: Sends emails to LLaMA 3.3 for classification
- **Code Node (Parse & Merge)**: Processes AI response and extracts structured data
- **Conditional Nodes**: Routes emails based on classification
- **Google Sheets Node**: Appends processed emails to digestion queue
- **Google Calendar Node**: Saves extracted events
- **Gmail Nodes**: Forward and feedback actions

---

### Workflow 2: 6hrs Digest

**Trigger:** Every 6 hours

**Process Flow:**
```
Schedule Trigger (Every 6 hours)
  ↓
Read DigestQueue from Google Sheets
  ↓
Check if Emails Exist
  ↓
Build Beautiful HTML Digest Email
  │ (Groups by priority, adds stats, formats cards)
  ↓
Send Digest Email
  ↓
Update Digest Queue Sheet
  │ (Marks emails as sent)
```

**Features:**
- Generates professional HTML email with styled cards
- Groups emails by priority: Medium, Low, Flagged for Review
- Shows statistics and counts
- Includes timestamps (IST timezone)
- Beautiful gradient header and footer
- Responsive design for all email clients

---

## 🔧 Setup & Configuration

### Prerequisites

1. **n8n Instance** (Self-hosted or cloud)
2. **Gmail Account** with OAuth2 access
3. **Google Sheets Account** for data storage
4. **Google Calendar Account** for event management
5. **Groq API Account** with API key

### Required Credentials (NOT included in this repo)

Configure these in n8n:
- **Gmail OAuth2 API**: For email access
- **Google Sheets OAuth2 API**: For data storage
- **Google Calendar OAuth2 API**: For event management
- **Groq API Key**: Insert via Header Authentication

### Google Sheets Setup

Create a Google Sheet with the following sheets:

**Sheet 1: DigestQueue** (gid=0)
```
Columns:
- subject
- from
- date
- priority (high/medium/low)
- reason
- snippet (first 200 chars)
- body (first 1000 chars)
- classification (spam/useful/unsure)
- timestamp
- sent_in_digest
```

**Sheet 2: FeedbackLog** (gid=396050601)
```
Columns:
- subject
- from
- classification (user's feedback)
- timestamp
```

---

## 🚀 How It Works

### Email Classification Flow

1. **Every 15 minutes**: System fetches unread emails from last 24 hours
2. **AI Analysis**: Groq LLaMA 3.3 analyzes each email and returns:
   ```json
   {
     "classification": "spam|useful|unsure",
     "priority": "high|medium|low",
     "reason": "classification reason",
     "is_event": true/false,
     "event_title": "extracted event title or null",
     "event_date": "YYYY-MM-DD or null",
     "event_time": "HH:MM or null",
     "event_location": "extracted location or null",
     "has_unsubscribe": true/false
   }
   ```

3. **Smart Routing**:
   - **Spam**: Logged but not forwarded
   - **Useful + High Priority**: Forwarded instantly + Added to digest queue
   - **Useful + Medium/Low**: Added to digest queue for later review
   - **Event Detected**: Saved to calendar + Added to digest
   - **Unsure**: Email sent back to user requesting categorization

### Digest Generation

1. **Every 6 hours**: System reads all queued emails from Google Sheets
2. **Beautiful Formatting**: Creates professional HTML email with:
   - Priority grouping (Medium, Low, Flagged)
   - Email statistics
   - Styled cards with snippets
   - Timestamp and footer
3. **Send & Update**: Delivers digest and marks emails as processed

---

## 📄 File Descriptions

### Workflow Configuration Files

**6hrs Digest.json**
- Main digest generation workflow
- Triggered every 6 hours
- Reads from DigestQueue and sends formatted emails
- Updates sheet to mark emails as sent

**Email Attachment Summarizer via Groq.json**
- Main email processing workflow
- Triggered every 15 minutes (configurable)
- Fetches emails, classifies them, and routes accordingly
- Handles instant forwarding and feedback collection

### Sample Output Files

**Gmail - 📬 Email Digest...html**
- Sample digest email showing format and styling
- Example of grouped emails by priority
- Demonstrates statistics display

**6hrs Digest.pdf** & **6hrs digested mail.pdf**
- PDF exports of sample digest outputs
- Shows real-world email summaries

### Workflow Images

**Main Workflow.png**
- High-level system architecture
- Shows main workflow components

**Project Structure.png**
- Detailed project overview
- Component relationships

**Hourly Digest workflow.png**
- Digest generation workflow visualization

**Hourly Digest sent.png**
- Sample output of sent digest

**When Unsure - It Asks.png**
- Feedback collection workflow

---

## 🛠️ Technologies Used

### Platform
- **n8n**: Open-source workflow automation platform

### AI & Processing
- **Groq LLaMA 3.3 70B**: Advanced language model for email classification
- **Groq API**: HTTP-based AI inference

### Integration Services
- **Gmail API**: Email fetching and sending
- **Google Sheets API**: Data storage and management
- **Google Calendar API**: Event management

### Data Format
- **JSON**: Workflow configuration and data exchange
- **HTML**: Email formatting and digest display

---

## 📝 Notes

- All personal email addresses, API credentials, and sensitive IDs have been redacted from this documentation
- Configure appropriate environment variables and secured credentials before deployment
- The system is configured for IST (Indian Standard Time) timezone for digest timestamps
- Email retention and archival policies depend on your Google Sheets storage limits
- Monitor n8n execution logs regularly for workflow health

---

## 🔒 Security Considerations

- Never commit API keys or credentials to version control
- Store all credentials in n8n's encrypted credential storage
- Limit Gmail API scopes to necessary permissions only
- Monitor Google Sheets access logs
- Implement rate limiting if processing high email volumes
- Regularly review and update the AI classification prompts

---

## 📊 Future Enhancements

- [ ] Machine learning model refinement based on user feedback
- [ ] Advanced filtering by sender domains or keywords
- [ ] Multiple recipient support for instant forwarding
- [ ] Customizable digest frequency
- [ ] Email thread grouping and conversation tracking
- [ ] Integration with additional calendar services
- [ ] Spam report aggregation and analysis
- [ ] Dashboard for classification statistics

---

**Created Date:** March 31, 2026  
**Last Updated:** March 31, 2026  
**Status:** Operational

For questions or support, refer to n8n documentation and Groq API documentation.
