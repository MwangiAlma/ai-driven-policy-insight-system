# AI-Driven Policy Insight System for Transparent Governance

An AI-powered system that transforms multilingual social media discussions and mainstream news into actionable policy insights through sentiment analysis, topic modeling, and predictive analytics.

## Overview

Public participation is essential to transparent and accountable governance. However, understanding public opinion at scale remains challenging, particularly in multilingual environments where citizens express their concerns across different digital platforms.

The **AI-Driven Policy Insight System** aims to bridge this gap by leveraging Natural Language Processing (NLP) and Machine Learning to analyse public discourse, identify emerging policy concerns, and forecast potential periods of heightened public dissatisfaction.

The system combines social media sentiment, thematic analysis, mainstream news coverage, and time-series forecasting to provide a more comprehensive understanding of public opinion in Kenya.

## Project Objectives

- Analyse multilingual public discourse to understand citizens' perceptions of government policies.
- Classify public sentiment into Negative (Threat), Neutral (Query), and Positive (Support).
- Identify emerging topics and policy concerns using unsupervised topic modeling.
- Cross-reference social media discussions with mainstream news coverage.
- Forecast negative sentiment trends and identify potential escalation risks.
- Generate data-driven insights to support transparent and responsive policymaking.

## Methodology

The system implements a hybrid NLP and predictive analytics pipeline consisting of the following components:

### 1. Data Collection and Preprocessing
Social media posts and Kenyan governance-related news articles are collected and prepared for analysis.

Text preprocessing includes:
- Lowercasing and normalization.
- URL and user mention removal.
- Emoji conversion into textual descriptions.
- Hashtag processing.
- Removal of irrelevant text and noise.

### 2. Multilingual Sentiment Analysis

The system fine-tunes **AfroXLMR**, a multilingual language model designed for African languages, using **LoRA (Low-Rank Adaptation)** for parameter-efficient fine-tuning.

The model classifies public discourse into three sentiment categories:

| Class | Interpretation |
|---|---|
| Negative | Threat / Opposition |
| Neutral | Query / Information-seeking |
| Positive | Support / Approval |

### 3. Topic Modeling

**BERTopic** and multilingual sentence embeddings are used to discover recurring themes within public discussions.

The system identifies topics driving public sentiment and aggregates sentiment distributions across topic clusters to determine which policy issues attract the strongest negative reactions.

### 4. News API Integration

The **World News API** is integrated to retrieve Kenyan governance and political news articles.

News content undergoes preprocessing, sentiment classification, and topic modeling. This enables comparison between public reactions on social media and narratives emerging in mainstream media.

### 5. Predictive Risk Forecasting

An **LSTM (Long Short-Term Memory)** neural network analyses historical negative sentiment trends to forecast potential changes in public dissatisfaction.

The forecasting component generates a seven-day outlook and uses a configurable 65% negative sentiment threshold as an experimental risk indicator.

### 6. Cross-Platform Analysis and Policy Insights

The final stage combines sentiment, topic modeling, news analysis, and forecasting results.

The system aims to identify:
- Policy issues generating significant negative sentiment.
- Emerging public concerns.
- Differences between social media reactions and mainstream news narratives.
- Potential escalation in negative public sentiment.
- Areas requiring further investigation and policy attention.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| NLP | Hugging Face Transformers, AfroXLMR |
| Fine-Tuning | PEFT, LoRA |
| Topic Modeling | BERTopic |
| Deep Learning | PyTorch |
| Forecasting | LSTM |
| Data Processing | Pandas, NumPy |
| News Integration | World News API |
| Visualization | Matplotlib, Seaborn |

## Expected Outcomes

- Multilingual sentiment classification of public discourse.
- Identification of major policy discussion themes.
- Comparative analysis of social media and mainstream news sentiment.
- Seven-day negative sentiment forecasts.
- Visual policy insights to support evidence-based decision-making.

## Ethical Considerations

This project is intended to support transparency and informed policymaking, not to suppress public participation or classify individual citizens as threats.

Sentiment classifications and predictive risk scores represent model-generated estimates, not definitive measures of public opinion or actual political risk. Results should be interpreted with consideration for linguistic diversity, model bias, sampling limitations, misinformation, and contextual factors.

The system is designed as a decision-support tool, with human interpretation and oversight remaining essential.

## Project Status

Development in progress.

## Contributors
Ruberwa Marxime
Fredrick Kisenge


## License

MIT License
