📊 Location-Based Intelligence System for Creative Suggestion & Media Planning

(BigQuery AI + BigFrames)


Colab Link : https://colab.research.google.com/drive/1Lzaw4eio7JWPoyrplqZ1G9PEjMhOdRxG?usp=sharing

Resources : https://tinyurl.com/BigqueryHackthon

Render Files : https://tinyurl.com/rendershackthon


🌍 Project Overview

This project demonstrates a location-based intelligence system that leverages BigQuery AI + BigFrames for:

Intelligent creative suggestion (matching ad copies with best-performing creatives).

Media planning with predictive modeling of sales performance.

Anomaly detection in real-world ad campaign data (invoice mismatches, high CPA dips, spikes).

Visualization dashboards combining maps, charts, and AI-generated insights.

It was built as part of a hackathon submission to showcase end-to-end usage of BigQuery AI, Vertex AI, and BigFrames in solving marketing analytics challenges.

🎯 Problem Statement

Marketers struggle with:

Creative optimization → choosing the right ad creative for the right region.

Media planning inefficiencies → allocating budgets fairly across regions and sources.

Trust in reporting → mismatches between invoices and actual platform spends.

Our solution combines AI-powered embeddings, forecasting, and anomaly detection to create a robust media planning & monitoring system.

💡 Solution Impact

Data-driven targeting: Allocates budget & sales targets across 5000+ locations.

Creative intelligence: Suggests best ad creative for each location via embeddings.

Transparency: Detects mismatches between reported spend vs invoiced spend.

Predictive planning: Uses ARIMA+ forecasting to anticipate future sales.

Interactive dashboards: Folium maps + AI summaries to help marketers act faster.

⚙️ Tech Stack

Google Cloud BigQuery AI:

ML.GENERATE_EMBEDDING for creative similarity search.

ARIMA_PLUS for sales forecasting.

BOOSTED_TREE_REGRESSOR for performance prediction.

ML.GENERATE_TEXT (LLM) for AI-generated summaries.

BigFrames: Scalable pandas-like interface for BigQuery data.

Python + Colab:

bigframes, google-cloud-bigquery, folium, matplotlib, geopandas.

📂 Repository Structure
├── media_plan_bigquery_ai.ipynb   # Main Colab notebook with full workflow
├── detailed_survey.txt            # Hackathon user survey
├── requirements.txt               # Python dependencies
├── README.md                      # Project documentation (this file)
└── data/                          # (Optional) Exported CSVs from BigQuery

🚀 How to Run
1. Clone Repository
git clone https://github.com/<your-username>/location-intelligence-media-planning.git
cd location-intelligence-media-planning

2. Install Dependencies
pip install -r requirements.txt

3. Open Notebook

Launch Jupyter/Colab:

jupyter notebook media_plan_bigquery_ai.ipynb


Or open in Google Colab directly.

4. Configure Project

In the notebook, set:

PROJECT_ID  = "your-gcp-project-id"
BQ_DATASET  = "Bengaluru"
BQ_LOCATION = "US"


Ensure your BigQuery tables & datasets exist or load provided CSVs into GCP.

📊 Key Datasets Used

(Stored in BigQuery under spends-456801.Bengaluru)

media_plan_actuals → Simulated campaign actuals (spend, sales, invoices).

media_plan_final → Final allocated media plan.

media_plan_last → Previous plan snapshot.

media_plan_top_5000 → Top 5000 locations.

pincode_latlng → Latitude/longitude mapping.

price_trend_images → Market trend creatives.

reviews, reviews_ai_clean, reviews_summary → User feedback data.

targets_synthetic / achievements_synthetic → Synthetic planned vs achieved metrics.

📈 Sample Outputs

AI-Powered Map Dashboard

Folium interactive map with budget allocation per location.

Top Locations Chart

Horizontal bar chart of top 12 locations by allocated budget.

Source-Level Media Plan

Table projecting spends, sales, leads, CPC, CPL for each channel.

Anomaly Detection

Detects invoice mismatches, high CPA dips, and positive sales spikes.

🧠 AI Components

Embeddings: Matching ad copies (ads_copy_embed) with renders (ads_renders_embed).

Forecasting: ARIMA+ forecasting future sales at location level.

Performance Model: Boosted tree regressor predicting performance score.

Generative AI: Vertex AI LLM generates plain-language summaries.

📺 Demo Video (Optional)

👉 (Add YouTube/Drive/Kaggle video link here if available)

👥 Team / Author

Pralaya Simha Yedida

Google Cloud + BigQuery AI practitioner

Focus: Marketing analytics, AI-driven planning, automation

📜 License

MIT License. Free to use and modify.

⚡ Pro tip: Judges should run the Colab notebook first, then explore the dashboard outputs + datasets.

