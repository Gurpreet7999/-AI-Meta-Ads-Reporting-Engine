# -AI-Meta-Ads-Reporting-Engine
Fully Automated Performance Reporting System with AI Insights  An end-to-end reporting automation that converts raw Meta Ads data into a client-ready Google Slides presentation — complete with updated charts, tables, and AI-generated insights — built using n8n + Meta API + Google Sheets API + Google Slides API + OpenRouter LLM.

# Automated Meta Ads Reporting to Google Slides & Sheets (n8n + AI)

This n8n workflow automatically creates **client‑ready Meta Ads performance reports** in Google Slides and Sheets. It pulls data from the Meta API, updates tables and charts, and uses AI to write human‑readable insights for each section.

---

## 🎯 The real‑world problem

If you run Meta ads for clients, you know the pain:

- Every week or month you:
  - Export data from Ads Manager.  
  - Build tables and charts in Google Sheets.  
  - Copy/paste into Google Slides.  
  - Write insights like: “Spend is up 15%, ROAS dropped slightly because CPC increased on Instagram Stories.”  
- This can easily take **1–2 hours per client** per reporting period.

Multiply that by 10+ clients and the reporting overhead becomes insane.

This workflow turns it into:

> “Every Monday morning, your clients already have a clean, updated deck + written insights in their inbox.”

---

## 🧠 What this workflow does

At a high level, it:

1. Duplicates a Slides + Sheets **reporting template**  
2. Pulls Meta Ads data for the chosen time period  
3. Fills Google Sheets tables with fresh data  
4. Updates / embeds charts in Google Slides  
5. Uses AI to summarize performance for each slide

Tech stack:

- **n8n** – orchestration  
- **Meta Marketing API** – performance data  
- **Google Sheets API** – tables & charts  
- **Google Slides API** – presentation updates  
- **OpenRouter / LLM** – writing insights & commentary

---

## 🧩 Detailed workflow steps

### 1. Trigger & template duplication

- A **Schedule** node runs weekly or monthly. [page:47]  
- The workflow:
  - Duplicates a **Google Slides template**:  
    - e.g. `ClientName – Meta Ads Report (Template)` → `ClientName – Meta Ads Report – 2026‑02`.  
  - Duplicates a **Google Sheets template** used as the data source for charts. [page:47][web:55]  

All subsequent edits are done on the new copies – the master templates remain untouched.

---

### 2. Fill Slide 1 – Account overview

- `Fetch Ad Account Name` node gets:
  - Client account name  
  - ID, currency, and reporting period info. [page:47]  
- `Build Slides First Page Update Body` prepares JSON with:
  - Report title  
  - Date range  
  - Account name  
- `Update Slides First Page` calls Google Slides API to update text fields on the first slide. [page:47]  

Result: Slide 1 shows “Meta Ads Performance – ClientName – Feb 2026”.

---

### 3. Fetch overall performance metrics

The workflow queries the Meta Ads API for aggregate metrics:

- Spend  
- Impressions, Reach  
- Clicks, CPC, CPM, CTR  
- Leads/Conversions, Cost per result  
- ROAS (if revenue is tracked) [page:47][web:48][web:52]  

Code nodes format this into a compact structure that can be shown:

- On slides as key numbers  
- In Sheets for historical tracking

---

### 4. AI‑generated performance summary

- A **Chat / LLM node** (e.g. OpenRouter) receives:
  - Current period metrics  
  - Comparison to previous period (if available)  
- Prompt asks for:
  - 3–5 bullet points summarizing performance  
  - Clear language, no jargon, client‑friendly tone [page:47][web:52][web:55]  

Example output:

> - Spend increased by 18% vs. last month, mainly due to new Reels campaigns.  
> - CTR improved from 1.2% to 1.8%, indicating stronger creatives.  
> - Cost per lead increased slightly from ₹260 to ₹285 as Instagram Stories became more expensive.

`Update Meta Ads Performance Summary` then writes this text directly into the overview slide.

---

### 5. Cost vs Reach analysis (Slide 3)

This block handles the “Cost vs Reach” slide:

- `Fetch Cost vs Reach Data`:
  - Pulls ad set/campaign data with spend and reach per entity. [page:47]  
- `Process Cost vs Reach Data with Padding`:
  - Shapes it into a table for Sheets (e.g. campaign name, spend, reach, cost per 1k reach).  
- `Update Sheets with Cost vs Reach Table`:
  - Writes rows into the dedicated tab in the duplicate Sheet.  
- The chart in Sheets automatically updates.  
- `Get Cost vs Reach Chart ID` & `Update Slides with Cost vs Reach Chart`:
  - Embed or refresh the chart on the corresponding slide. [page:47][web:52]  
- `Generate Cost vs Reach AI Summary`:
  - LLM explains the relationship:
    - “These 3 campaigns deliver cheaper reach; these are inefficient.”  

The slide now has both a visual chart and a written explanation.

---

### 6. Top campaigns performance (Slide 5)

This slide answers: “Which campaigns drove the results?”

- `Fetch Top 5 Campaigns by Cost`:
  - Sorts campaigns by spend, picks top 5. [page:47]  
- `Process Campaigns Performance Table Data`:
  - Builds a table (campaign, spend, results, CPL/CPA, ROAS).  
- `Update Slides Campaigns Performance Table`:
  - Writes table to the slide’s table element.  
- `Campaigns Performance Summary`:
  - LLM highlights:
    - Best and worst performers  
    - Which campaigns should be scaled or paused  

Clients instantly see where the money is going and what’s working.

---

### 7. Objective, platform & placement breakdown

Several node groups handle more detailed breakdowns:

- **By objective** (Slide 6): [page:47]  
  - Leads vs Traffic vs Sales vs Engagement campaigns.  
  - Which objective is driving most value and at what cost.  

- **By platform** (Slide 8): [page:47]  
  - Facebook vs Instagram vs Audience Network.  
  - Performance differences per platform.  

- **By placement** (Slide 9): [page:47]  
  - Feeds, Stories, Reels, Right Column, etc.  
  - Where the best cost per result is coming from.  

Each block:

1. Fetches data from Meta Ads API.  
2. Writes tables into Sheets.  
3. Updates charts in Slides.  

Optionally, each section can also have an AI summary node, similar to the overview.

---

### 8. Demographics – age & gender (Slide 10)

This part shows **who** is responding to your ads:

- `Fetch Age Groups Data`:
  - Performance by age bracket (18–24, 25–34, etc.). [page:47]  
- `Fetch Gender Data`:
  - Performance by gender (Male, Female, Unknown).  
- Tables are populated in Sheets, charts updated.  
- `Update Slides Demographics Table and Chart` syncs visuals to the slides. [page:47][web:52]  

This helps answer questions like:

- “Which age group has the cheapest CPL?”  
- “Is one gender driving most of the purchases?”

---

### 9. Final deliverable

At the end of the workflow run, you have:

- A **Google Slides deck**:
  - Updated title & dates  
  - Key metrics  
  - Cost vs reach chart & analysis  
  - Top campaigns performance table & narrative  
  - Objective, platform, placement & demographic breakdown  
- A **Google Sheets file**:
  - All the raw tables backing your charts  
  - Can be used for deeper analysis if needed [page:47][web:55]  

You can now:

- Auto‑email the link to clients.  
- Add it to a client portal / Notion page.  
- Present it on a review call without touching Ads Manager.

---

## 🧪 Real‑life scenario

Suppose you manage 12 Meta Ads clients:

- Before:
  - 1–2 hours per client per month to compile reports.  
  - That’s 12–24 hours of pure reporting work.  

- After:
  - The workflow runs on schedule.  
  - 12 decks are created & updated automatically.  
  - You spend maybe 10–15 minutes scanning each, adding human nuance if needed.

Even if you save just 1 hour per client, that’s **12+ hours per month** you can reinvest into strategy, creatives, and testing – the work that actually improves performance instead of just documenting it.

---

## ⚙️ Setup & requirements

- n8n (self‑hosted or cloud)  
- Meta Marketing API app with access to the ad accounts  
- Google Cloud project with:
  - Slides API enabled  
  - Sheets API enabled  
- Google service account or OAuth credentials connected in n8n  
- One **Slides template** and one **Sheets template** prepared

---

## 📂 Files

- `/workflow.json` – n8n workflow export  
- `/templates/` – sample Google Slides & Sheets template screenshots or structure  
- `/examples/` – anonymized example reports (PDFs)  

---

## 🚀 Possible improvements

- Add an email node to automatically send the report link to the client.  
- Add Slack/Telegram notifications when each report is ready.  
- Store previous months’ metrics in a DB to generate YoY / QoQ charts.
