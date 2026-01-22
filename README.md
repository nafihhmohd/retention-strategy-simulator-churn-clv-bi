# 🚀 Retention Strategy Simulator  
### Churn, CLV & ROI-Driven Decision Analytics

## 📌 Overview
This project builds an **end-to-end decision-support analytics solution** to help businesses reduce revenue loss from customer churn.

Instead of stopping at churn prediction, the project goes further by:
- Quantifying **revenue at risk** using Customer Lifetime Value (CLV)
- Simulating **retention strategies** with costs and success rates
- Comparing strategies using **net value and ROI**
- Delivering an **interactive Power BI dashboard** with what-if analysis

The focus is on **transparent, business-ready insights**, not black-box modeling.

---

## 🎯 Business Problem
Not all churn is equally harmful.

This project answers:
- How much future revenue is actually at risk?
- Which retention strategies create value — and which destroy it?
- Which customers should be targeted, and which should not?
- How sensitive are decisions to cost and success assumptions?

---

## 🧠 Solution Approach
The solution is structured into **four clear phases**.

### Phase 1 — Revenue at Risk
- Cleaned and prepared transaction-level retail data (Online Retail II)
- Defined churn using inactivity-based logic
- Estimated 6-month CLV using probabilistic models
- Calculated **revenue at risk** and customer risk tiers

### Phase 2 — Retention Strategy Simulation
- Simulated multiple retention strategies (Discount, Loyalty, Engagement)
- Assigned realistic costs and success rates
- Calculated expected revenue saved, net value, and ROI
- Identified value-creating vs value-destroying strategies

### Phase 3 — Customer-Level Decisioning (Power BI)
- Visualized which high-risk customers are worth targeting
- Demonstrated selective retention instead of blanket spending
- Enabled drill-down from strategy to customer impact

### Phase 4 — What-If & Scenario Analysis
- Built interactive sliders for cost and success assumptions
- Stress-tested strategies under different scenarios
- Identified break-even and risk-sensitive strategies

---

## 📊 Power BI Dashboard
The Power BI dashboard is designed for **decision-makers**, not just analysts.

**Pages included:**
## Executive Overview (problem size, ROI, net value)
![](str_dash1.png)
## Strategy Comparison (cost vs benefit)
![](str_dash2.png)
## Customer-Level Decisioning (who to target)
![](str_dash3.png)
## What-If Retention Simulator (scenario & risk analysis)
![](str_dash4.png)

> The dashboard converts analytics into **actionable business decisions**.

---

## 🛠 Tools & Technologies
- **Python:** pandas, numpy, scikit-learn, lifetimes  
- **Power BI:** DAX, data modeling, what-if parameters  
- **Data:** Online Retail II (transaction-level retail data)

---

## 🔍 Key Insights
- Revenue loss is concentrated among a small subset of customers
- High-cost discount strategies destroy value at scale
- Low-cost engagement campaigns deliver modest but positive ROI
- Retention efforts should be **selective, not blanket**
- Strategy outcomes are highly sensitive to cost assumptions

---

## 💼 Business Use Cases
- Customer retention planning  
- Marketing budget optimization  
- Revenue risk assessment  
- Scenario-based decision support  
- Executive BI reporting  

---

## 🏁 Why This Project Matters
This project demonstrates:
- End-to-end analytical thinking
- Financial reasoning beyond prediction
- Prescriptive analytics and scenario planning
- BI storytelling aligned with real business decisions

The techniques used here are directly transferable to **Data Analyst** and **BI Developer** roles.

---

## 👤 Author
**Muhammed Nafih**  
Data Analyst | BI Developer

🔗 **LinkedIn:**  
https://www.linkedin.com/in/nafihhmohd/

---

## ▶️ How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/nafihhmohd/retention-strategy-simulator-churn-clv-bi.git
