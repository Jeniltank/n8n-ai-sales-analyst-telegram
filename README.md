# 🤖 AI Sales Analyst Bot – n8n

**Automated Daily Sales Analysis | Gemini AI | Google Sheets | QuickChart | Telegram**

An intelligent, automated sales analytics workflow built with **n8n, Google Sheets, JavaScript, Google Gemini AI, QuickChart, and Telegram**.

This project transforms raw daily sales data into actionable business insights. It automatically calculates revenue trends, identifies unusual sales patterns, generates visual reports, and delivers concise executive summaries directly to Telegram.

The goal is simple: **Turn raw sales data into meaningful business decisions — automatically.**

---

## 🚀 Key Features

- **Automated Scheduling:** Runs daily using the n8n Schedule Trigger.
- **Google Sheets Integration:** Fetches daily sales data through an HTTP Request.
- **Data Processing:** Parses CSV data, handles currency formatting and quoted values.
- **Deterministic Calculations:** Performs all numerical calculations using JavaScript instead of relying on AI.
- **Revenue Trend Analysis:** Compares actual revenue against the four-week weekday average.
- **Anomaly Detection:** Flags revenue deviations of ±25% or more.
- **AI-Powered Insights:** Uses Google Gemini to generate concise executive summaries.
- **Data Visualization:** Generates actual vs. normal revenue bar charts using QuickChart.
- **Telegram Notifications:** Sends sales charts and AI-generated reports directly to Telegram.

---

## 🏗️ Workflow Architecture

The entire process is automated using an n8n workflow.

### Workflow Diagram

```mermaid
flowchart TD
    A["⏰ Schedule Trigger"] --> B["🌐 HTTP Request"]
    B --> C["⚙️ JavaScript Code"]
    C --> D["✨ Google Gemini AI"]
    D --> E["📱 Telegram Notification"]

    B1["Fetch Google Sheets CSV"] -.-> B
    C1["Calculate Revenue & Detect Anomalies"] -.-> C
    D1["Generate Executive Summary"] -.-> D
    E1["Send Chart & Report"] -.-> E

    style A fill:#1f2937,color:#fff
    style B fill:#1f2937,color:#fff
    style C fill:#1f2937,color:#fff
    style D fill:#1f2937,color:#fff
    style E fill:#1f2937,color:#fff
```

### How It Works

| Step | Component | Responsibility |
|---|---|---|
| 1 | Schedule Trigger | Starts the workflow automatically. |
| 2 | HTTP Request | Retrieves sales CSV data from Google Sheets. |
| 3 | JavaScript Code | Processes sales data, calculates revenue trends, and detects anomalies. |
| 4 | Gemini AI | Generates an executive summary and actionable recommendations. |
| 5 | Telegram | Delivers the generated chart and report. |

---

## 🧠 Sales Analysis Logic

One important design decision in this project is separating **data calculations from AI interpretation**.

All calculations are handled programmatically using JavaScript. Gemini AI is responsible only for interpreting the calculated results and explaining them in natural language.

### 1. Revenue Analysis

Calculates actual revenue using the sales dataset and compares it against the historical average.

### 2. Four-Week Weekday Baseline

Compares each day's revenue with the average revenue for the corresponding weekday over the previous four weeks.

### 3. Anomaly Detection

Identifies unusual revenue movements using a ±25% deviation threshold.

| Condition | Result |
|---|---|
| Revenue increases by 25% or more | Positive anomaly |
| Revenue decreases by 25% or more | Negative anomaly |
| Revenue remains within ±25% | Normal performance |

### 4. AI-Generated Insights

Google Gemini receives the calculated results and generates an executive summary of fewer than 80 words, including a practical next step.

**Why this approach?**

- Prevents AI from inventing numerical results.
- Keeps calculations consistent and reproducible.
- Makes the analysis easier to validate.
- Uses AI where it adds the most value: interpretation and communication.

---

## 📊 Data Visualization

The workflow uses **QuickChart** to generate bar charts comparing actual revenue against normal revenue across different cities.

The visualization helps managers quickly identify:

- Cities performing above expectations.
- Cities experiencing revenue drops.
- Differences between actual and historical performance.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| [n8n](https://n8n.io/) | Workflow automation |
| [Google Sheets](https://sheets.google.com/) | Sales data source |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Data processing and calculations |
| [Google Gemini](https://ai.google.dev/) | AI-generated business insights |
| [QuickChart](https://quickchart.io/) | Chart generation |
| [Telegram](https://telegram.org/) | Report delivery |

---

## ⚙️ Setup & Configuration

### Prerequisites

Before running this project, make sure you have:

- An n8n instance (local or cloud).
- A Google Sheets document containing sales data.
- A Google Gemini API key.
- A Telegram bot created using BotFather.
- A Telegram chat ID.

### Step 1: Set Up Google Sheets

Prepare your sales dataset in Google Sheets and make it accessible to the workflow.

The dataset should contain the sales information required for revenue calculations and city-wise comparisons.

### Step 2: Configure HTTP Request

Configure the HTTP Request node to retrieve the Google Sheets data in CSV format.

### Step 3: Configure JavaScript Code

Use the Code node to:

- Parse CSV records.
- Clean and normalize sales values.
- Calculate actual revenue.
- Calculate historical weekday averages.
- Detect revenue anomalies.
- Prepare chart data.

### Step 4: Connect Google Gemini

Configure your Gemini API credentials and connect the model to the **Message a Model** node.

Provide the calculated sales metrics as input and instruct Gemini to generate a concise executive summary.

### Step 5: Configure QuickChart

Generate a bar chart URL using the calculated city-wise revenue data.

### Step 6: Connect Telegram

Configure Telegram credentials and the destination chat ID.

Use the Send a Photo node to deliver the chart along with the generated report.

### Step 7: Activate the Workflow

Configure the Schedule Trigger according to your preferred reporting schedule and activate the workflow.

---

## 📱 Expected Output

The Telegram report is designed to provide managers with:

- Daily revenue performance.
- City-wise sales comparison.
- Positive and negative anomalies.
- Actual vs. normal revenue visualization.
- AI-generated executive summary.
- Actionable next steps.

The objective is to make daily sales monitoring simple, visual, and actionable.

---

## 🎯 Project Objectives

This project demonstrates how multiple technologies can work together to build an intelligent business automation system.

Key objectives:

1. Automate repetitive sales reporting.
2. Reduce manual data analysis.
3. Identify unusual revenue patterns.
4. Convert numerical results into understandable insights.
5. Deliver business intelligence through a familiar messaging platform.

---

## 🔮 Future Improvements

Potential enhancements for future versions:

- Interactive sales dashboards using Power BI.
- Weekly and monthly performance reports.
- More advanced anomaly detection.
- Automated email reporting.
- Sales forecasting using machine learning.
- Multi-branch and multi-region analysis.
- Historical sales trend visualization.

---

## 👨‍💻 Author

**Jenil Tank**

AI Developer | Python | AI/ML | n8n | Workflow Automation

---

⭐ **If you find this project useful, consider giving it a star!**

*Built with n8n, JavaScript, Gemini AI, and automation.*
