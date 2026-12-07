# HealthScope — Health Analysis Dashboard

> A full-stack Flask web application that analyses a user's lifestyle through a 15-question health questionnaire and generates an interactive, data-visualized health dashboard.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?style=flat&logo=plotly&logoColor=white)](https://plotly.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-07405E?style=flat&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-PythonAnywhere-blue?style=flat)](https://suma9108.pythonanywhere.com)

---

## Overview

**HealthScope** turns a short, simple questionnaire into a personalised, visual health report. Users answer 15 questions across five lifestyle pillars — sleep, physical activity, mental health, hydration, and screen time — and receive an instant, colour-coded dashboard built with interactive Plotly charts, a BMI gauge, and actionable, rule-based health suggestions.

The project was built as a hands-on demonstration of how raw self-reported data can be transformed into meaningful, interpretable health insights using simple scoring algorithms — no machine learning required.

** Live Demo:** [suma9108.pythonanywhere.com](https://suma9108.pythonanywhere.com)

---

##  Features

-  **Multi-step questionnaire** — 15 questions across 5 health categories 
-  **Client-side validation** — prevents incomplete submissions before scoring
-  **Rule-based scoring engine** — converts raw answers into 0–100 scores per category using weighted, evidence-informed logic
-  **Interactive dashboard** — 8+ Plotly visualisations including bar, pie, radar, and gauge charts
-  **BMI calculator** — live BMI computation with category classification (Underweight / Normal / Overweight / Obese)
-  **Personalised suggestions** — dynamic, condition-based health tips generated per category
-  **Persistent storage** — SQLite database logs every submission for potential longitudinal analysis
-  **Responsive design** — fully usable on mobile, tablet, and desktop
-  **Custom UI** — glassmorphism-styled interface built on Bootstrap 5 with bespoke CSS

---

##  Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, Flask |
| **Database** | SQLite |
| **Visualisation** | Plotly.js |
| **Frontend** | HTML, CSS |
| **Hosting** | PythonAnywhere |
| **Version Control** | Git & GitHub |

---

##  Project Architecture

```
health-analysis/
├── app.py                  
├── database.py             
├── scoring.py              
├── requirements.txt        
│
├── templates/              
│   ├── base.html           
│   ├── index.html          
│   ├── questionnaire.html  
│   └── dashboard.html        
│
└── static/
    └── css/
        └── style.css        
```

---

## How It Works

```
User fills questionnaire  →  Form data sent via POST
        ↓
scoring.py computes per-category scores (0–100) + BMI
        ↓
Results saved to SQLite  +  stored in session
        ↓
dashboard.html renders Plotly charts from scored data
        ↓
Rule-based engine attaches contextual suggestions per category
```

### Scoring Methodology

Each of the five health categories is scored out of 100 using weighted sub-criteria. For example, the **Sleep** score combines:
- Sleep duration (50%) — optimal range 7–9 hours
- Quality of rest (25%) — self-reported frequency of waking up rested
- Sleep continuity (25%) — frequency of trouble falling/staying asleep

Scores are mapped to qualitative bands:

| Score Range | Badge |
|---|---|
| 85–100 | 🟢 Excellent |
| 65–84 | 🔵 Good |
| 40–64 | 🟡 Fair |
| 0–39 | 🔴 Needs Improvement |

The **Overall Health Score** is the mean of all five category scores.

---

##  Getting Started

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/Su-ma679/health-analysis.git
cd health-analysis

# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

# Install dependencies
pip install flask plotly

# Run the app
python app.py
```

Open your browser at **`http://127.0.0.1:5000`** that is local at your own laptop

---

##  Screenshots

### Landing Page
![Landing Page](screenshots/landing.png)

### Questionnaire
![Questionnaire](screenshots/questions.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

## 🎥 Demo Video

[![Watch the demo](https://img.youtube.com/vi/T2MdiVc5xqk/maxresdefault.jpg)](https://youtu.be/T2MdiVc5xqk)


##  Disclaimer

This project was built  as part of a biology coursework assignment on health data analysis for engineering 2nd year mini-project. It is **not a substitute for professional medical advice, diagnosis, or treatment**. The scoring logic is rule-based and illustrative, not clinically validated.

---

##  Future Improvements

- [ ] User authentication to track health trends over time
- [ ] Export dashboard results as a downloadable PDF report
- [ ] Admin analytics view across aggregated (anonymised) responses
- [ ] Migrate scoring to a configurable JSON ruleset for easier tuning
- [ ] Add unit tests for the scoring engine

---

##  Author

Built by **[Uma]** as a Biology  mini-project which is also holds for data analytics.

If you found this useful, consider giving the repo a ⭐!
