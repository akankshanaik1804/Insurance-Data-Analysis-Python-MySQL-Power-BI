# 🛡️ Insurance Data Analysis | Python + MySQL + Power BI

End-to-end analytics project for **PRISM Insurance Pvt. Ltd.**: data is cleaned with **Python**, stored in **MySQL**, and visualized in **Power BI**.

![Dashboard](images/dashboard.png)
![Feedback Dashboard](images/feedback_dashboard.png)

## 🔄 Workflow
`CSV / Excel → MySQL → Power BI (Python sentiment analysis) → Dashboard`

## 📊 Dashboard Features
- Premium, Coverage, and Claim Amount KPIs
- Claims by Status (Rejected, Settled, Pending)
- Premium by Policy Type
- Claim Amount by Age Group
- Active vs Inactive Policies
- Customer Gender Split
- Customer Feedback: Word Cloud and Sentiment Analysis

## 🛠️ Tools
Python (pandas, TextBlob) • MySQL • Power BI (DAX) • Git

## 📁 Structure
```
data/      → InsuranceData.csv, Insurance_Customer_Feedback.xlsx
sql/       → create_tables.sql
python/    → sentiment_analysis.py (also used inside Power BI)
powerbi/   → Insurance_Data_Analysis.pbix
images/    → dashboard screenshots
```

## 💬 Sentiment Analysis (Python in Power BI)

Customer feedback is scored with **TextBlob** directly inside Power Query.

**Setup (one time)**
1. Install the packages: `pip install pandas textblob`
2. In Power BI Desktop, go to **File** > **Options and settings** > **Options** > **Python scripting** and select your Python folder.

**Steps in Power BI**
1. Close Power BI Desktop completely, then reopen `Insurance_Data_Analysis.pbix`.
2. Click **Transform data**.
3. Select the **customer feedback** table.
4. Go to **Transform** > **Run Python script**.
5. Paste the code below and click **OK**.

```python
from textblob import TextBlob

dataset["Sentiment Score"] = dataset["Feedback"].fillna("").apply(
    lambda x: TextBlob(str(x)).sentiment.polarity
)

def get_sentiment(score):
    if score > 0:
        return "Positive"
    elif score < 0:
        return "Negative"
    else:
        return "Neutral"

dataset["Sentiment"] = dataset["Sentiment Score"].apply(get_sentiment)
```

**Expected output:** two new columns, `Sentiment Score` and `Sentiment`.

> Make sure the feedback column is named `Feedback`. If it has a different name, update the code.

## ▶️ How to Run
1. Run `sql/create_tables.sql` in MySQL Workbench.
2. Install the Python packages: `pip install pandas textblob`
3. Open `powerbi/Insurance_Data_Analysis.pbix` in Power BI Desktop.
4. Follow the **Sentiment Analysis** steps above if the sentiment columns are missing.
5. Click **Refresh**.

## 👤 Author
**Akanksha Naik** | [GitHub](https://github.com/akankshanaik1804)
