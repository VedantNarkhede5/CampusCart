<div align="center">

<img src="welcome.png" alt="CampusCart Welcome Page" width="100%" style="border-radius: 12px;" />

<br/>
<br/>

<h1>🛒 CampusCart</h1>

<p><strong>AI-Powered College Marketplace — Buy & Sell Academic Resources Within Your Campus</strong></p>

<p>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</p>

</div>

---
<div align="center">

<img src="welcome.png" alt="CampusCart welcome page" width="100%" />

# 🛒 CampusCart

**A college marketplace with AI-based recommendations and a chatbot**

🔗 **[Live demo](https://campuscart-ai-woab.onrender.com)** (the first visit may take about a minute to load)

</div>

Students buy and sell notes, books, question papers and stationery within their campus, and pay by Cash or UPI at pickup.

## 📝 Project Summary

**CampusCart | AI-Powered Campus Marketplace**
*Python, Django, scikit-learn, Google Gemini API*

🔗 **Live demo:** https://campuscart-ai-woab.onrender.com

- Developed a marketplace for students to buy and sell academic resources, with listings, cart, orders and reviews.
- Implemented content-based recommendations using TF-IDF and cosine similarity on students' views, cart adds and purchases.
- Built an intent classification model (TF-IDF, Logistic Regression) with 82% cross-validation accuracy on 195 hand-written examples.
- Designed a hybrid chatbot using retrieval-augmented generation (RAG), with Gemini as a fallback for uncertain queries and an offline basic mode.

**AI concepts:** Machine Learning, Natural Language Processing, Text Vectorization (TF-IDF), Cosine Similarity, Intent Classification, Recommender Systems, RAG, Large Language Models

## ✨ Features

- Sign up, login and student profiles
- Add, edit and delete listings, with photos and an urgent tag
- Cart, checkout and order tracking
- Seller dashboard, reviews, ratings and notifications
- Personalised recommendations
- **Ask CampusCart** chatbot

## 🛠️ Tech Stack

| Part | Technology |
|---|---|
| Backend | Python, Django |
| Frontend | HTML, CSS, JavaScript |
| Data | `data.json`, queried through a local SQLite copy |
| Machine learning | scikit-learn |
| Generative AI | Google Gemini API |
| Deployment | Render, Gunicorn, WhiteNoise |

## 🤖 How the AI Works

### Recommendations (content-based filtering)
1. TF-IDF turns each product's title, category and description into numbers.
2. A student's views, cart adds and purchases form their interest profile.
3. Cosine similarity finds the closest products that are still for sale.

New students see urgent and recent listings first.

### Chatbot (hybrid)
1. An intent classifier (TF-IDF + Logistic Regression) answers common questions about buying, selling, payment, cancellation, reviews and listings.
2. Product questions are answered by searching the real listings, including budgets such as "under 300".
3. When the model is unsure, Gemini answers using the retrieved listings (retrieval-augmented generation).

Without a Gemini key, the chatbot still works in a basic mode.

The intent model scored **82% in 5-fold cross-validation** on 195 hand-written example sentences.

## 🚀 Run Locally

Requires Python 3.12 or newer.

```bash
python -m venv venv
venv\Scripts\activate            # Windows
source venv/bin/activate         # macOS / Linux

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000

### Gemini key (optional, free tier)
Create a key at https://aistudio.google.com/apikey and save it, alone, in `gemini_key.txt` beside `manage.py`. This file is ignored by Git.

### Tests
```bash
python manage.py test marketplace
```

## 🌐 Deploy on Render

| Setting | Value |
|---|---|
| Build Command | `bash build.sh` |
| Start Command | `gunicorn backend.wsgi:application --workers 1` |

| Environment variable | Value |
|---|---|
| `SECRET_KEY` | A long random text |
| `GEMINI_API_KEY` | Your Gemini key |
| `PYTHON_VERSION` | `3.13.5` |

## 💾 About the Data

- `data.json` is the saved data and is rewritten after every change.
- `cache.sqlite3` is built from it by `migrate`. After editing `data.json` by hand, delete the cache and run `migrate` again.
- On Render's free plan, new data and uploaded images are lost on restart or redeploy. Real use needs persistent storage.
- `data.json` contains user details and password hashes, so keep the repository private.

## 📁 Project Structure

```
accounts/      Sign up, login, profiles
marketplace/   Products, cart, orders, reviews
  recommendation.py   Recommendations
  intent_model.py     Intent classifier
  intents.json        Training sentences
  chatbot.py          Chatbot logic
jsonstore/     Saves and loads data.json
backend/       Settings and URLs
templates/     Pages and chat widget
static/        CSS, JavaScript, images
```

## 🔄 Order Flow

**Buyer:** browse → add to cart → check out → meet the seller → pay → mark completed → review

**Seller:** add product → receive order → confirm place and time → meet the buyer → receive payment
