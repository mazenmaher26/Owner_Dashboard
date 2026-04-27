# 🏪 AroundU — Owner Dashboard

Streamlit-based store & property owner portal for the **AroundU** hyper-local place discovery app, covering Beni Suef, Egypt.

---

## Features

- **Overview** — Visits, saves, ratings, and review KPIs for your place
- **Analytics** — Detailed visit trends, user engagement over time
- **Reviews** — View and monitor customer reviews
- **Chatbot Stats** — Track chatbot interactions for your place
- **Anomaly Detection** — Spot unusual activity patterns (via ML API)
- **Location Logic** — Live visitor heatmap, active pins, peak hour, opportunity zones
- **Notifications** — Request platform-wide notifications (subject to admin approval)
- **Housing Management** — List and manage property rentals (for property owners)

---

## Owner Types

| Type | Access |
|---|---|
| `COMMERCIAL` | Store analytics, reviews, chatbot, anomaly, location |
| `PROPERTY` | Housing listings, property management |

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Streamlit |
| Charts | Plotly |
| Maps | Folium + streamlit-folium |
| Backend | Django/FastAPI (Railway) |
| ML APIs | Hugging Face Spaces |

---

## Setup & Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/mazenmaher26/<your-repo>.git
cd <your-repo>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the dashboard
streamlit run finallll_fixed.py
```

---

## Deployment (Streamlit Cloud)

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Select repo → set **Main file path** to `finallll_fixed.py`
4. Click **Deploy**

---

## Backend Base URL

```
https://aroundubackend-production.up.railway.app/api
```
