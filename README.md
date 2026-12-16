# n8n Automation Workflows

A collection of my [n8n](https://n8n.io) workflows as I learn AI automation and API integration.

## Workflows

| Workflow | What it does | Tools |
|---|---|---|
| [AI Sentiment Analysis](#ai-sentiment-analysis) | Analyzes the sentiment of form submissions and logs the results | n8n, Google Gemini, Google Sheets |
| [Hotel Booking](#hotel-booking) | Saves booking form submissions as records | n8n, Airtable |

---

## AI Sentiment Analysis

![AI Sentiment Analysis workflow](sentiment.jpg)

**Flow:** Form submission → Gemini (LLM Chain) → Merge → Google Sheets

1. A user submits a form.
2. Google Gemini analyzes the sentiment of the input.
3. The original input and the model’s result are merged.
4. The combined data is appended as a new row in Google Sheets.

---

## Hotel Booking

![Hotel Booking workflow](hotel.jpg)

**Flow:** Form submission → Airtable

1. A user submits the booking form.
2. A new record is created in Airtable.

---

## How to Use

1. Download the workflow’s JSON file.
2. In n8n, create a new workflow, open the **⋯** menu and choose **Import from File**.
3. Add your own credentials (Gemini, Google Sheets or Airtable).
4. Select your own sheet or base, then run the workflow.

> No API keys or credentials should be stored in this repository.

## About Me

**Nada Ayman**, Computer Science and AI student at Cairo University, interested in AI automation.
