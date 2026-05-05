# 🩺 MamaAlert

> **AI-powered maternal danger-sign triage and geospatial facility routing for Nigerian mothers**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.x-red.svg)](https://streamlit.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange.svg)]()
[![Made in Nigeria](https://img.shields.io/badge/Made%20in-Nigeria%20🇳🇬-008751.svg)]()

---

## 🌍 The Problem

Nigeria has one of the highest maternal mortality rates in the world — approximately **820 deaths per 100,000 live births**. The majority of these deaths are preventable. The core barriers are:

- Delayed recognition of danger signs during pregnancy and postpartum
- Limited access to nearby healthcare facilities, especially in rural LGAs
- Poor nutritional awareness leading to high-risk pregnancies
- No affordable, accessible tool that bridges these gaps for everyday women

**MamaAlert exists to close that gap.**

---

## 💡 What MamaAlert Does

MamaAlert is a three-layer intelligent system that helps pregnant women and new mothers stay safe:

### 1. 🤖 Symptom Triage (AI Chatbot Layer)
A woman describes her symptoms in plain English or Nigerian Pidgin. MamaAlert classifies her risk level:

| Risk Level | Meaning | Action |
|------------|---------|--------|
| 🟢 Low | Normal symptoms | Self-care tips provided |
| 🟡 Medium | Concerning signs | Advised to visit a clinic soon |
| 🔴 Urgent | Danger signs detected | Immediate referral recommended |

### 2. 🧠 Risk Prediction (ML Layer)
A trained machine learning model evaluates key maternal health indicators — including age, parity, symptom history, and nutrition status — to generate a personalised risk score with plain-language explanations.

### 3. 🗺️ Geospatial Facility Routing (Map Layer)
Given a user's state or LGA in Nigeria, MamaAlert maps the nearest Primary Health Centres (PHCs) and hospitals, with distance estimates and routing guidance — built on real Nigerian facility data.

---

## 🏗️ Architecture Overview

```
mamaalert/
├── data/
│   ├── raw/                    # Source datasets (EM-DAT, WHO, facility data)
│   └── processed/              # Cleaned, model-ready data
├── notebooks/
│   └── 01_eda_and_model.ipynb  # Exploratory analysis + model training
├── app/
│   └── main.py                 # Streamlit application entry point
├── models/
│   └── risk_model.pkl          # Trained maternal risk classifier
├── utils/
│   ├── triage.py               # Symptom classification logic
│   ├── geo_utils.py            # Geospatial helpers
│   └── nlp_utils.py            # Text preprocessing
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🔬 Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend | Streamlit | Interactive web app UI |
| ML Model | Scikit-learn | Maternal risk classification |
| Geospatial | GeoPandas, Folium | Facility mapping and routing |
| NLP | spaCy / regex | Symptom extraction from free text |
| Data | Pandas, NumPy | Data processing pipeline |
| Visualisation | Plotly, Matplotlib | Risk dashboards and charts |
| Deployment | Streamlit Cloud / Render | Live public demo |

---

## 📊 Data Sources

- **WHO Global Health Observatory** — maternal mortality and health indicators
- **Nigeria Health Facility Registry (NHFR)** — geo-coordinates of PHCs and hospitals
- **DHS Programme** — Nigeria Demographic and Health Survey microdata
- **Synthetic augmentation** — carefully generated training samples for underrepresented risk profiles

---

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.10+
pip
git
```

### Installation

```bash
# Clone the repository
git clone https://github.com/Code-blize/mamaalert.git
cd mamaalert

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run the App

```bash
streamlit run app/main.py
```

The app will open at `http://localhost:8501`

---

## 📈 Model Performance

> *(To be updated as training progresses)*

| Metric | Score |
|--------|-------|
| Accuracy | — |
| Precision (Urgent class) | — |
| Recall (Urgent class) | — |
| F1 Score | — |
| AUC-ROC | — |

Model interpretability is a core design principle — every prediction comes with a human-readable explanation of contributing factors.

---

## 🗺️ Roadmap

- [x] Project scaffolding and README
- [ ] Data collection and cleaning pipeline
- [ ] Exploratory data analysis (EDA) notebook
- [ ] Baseline ML model (Logistic Regression)
- [ ] Improved model (Random Forest + feature importance)
- [ ] Streamlit triage UI
- [ ] Nigerian health facility map integration
- [ ] Geospatial routing layer
- [ ] Pidgin language support
- [ ] Multilingual expansion (Yoruba, Hausa, Igbo)
- [ ] Public deployment (Streamlit Cloud)
- [ ] API layer (FastAPI) for third-party integration

---

## 🤝 Contributing

MamaAlert is an open-source project. Contributions, feedback, and collaborations — especially from Nigerian health workers, data scientists, and community advocates — are warmly welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 👩‍💻 Author

**Blessing Obasi-Uzoma**
Physics Graduate · Geospatial Data Scientist · AI/ML Engineer

- 🌐 Portfolio: [code-blize.github.io/geosim-futo](https://code-blize.github.io/geosim-futo)
- 💼 LinkedIn: [linkedin.com/in/blessingobasiuzoma](https://linkedin.com/in/blessingobasiuzoma)
- ✍️ Medium: [medium.com/@blessingobasiuzoma](https://medium.com/@blessingobasiuzoma)
- 🐙 GitHub: [github.com/Code-blize](https://github.com/Code-blize)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [HelpMum Africa](https://helpmum.org) for their open-source maternal health tools (MamaBot-Llama, Vax-Llama) which inspired this project
- The Nigerian health workers and community health officers whose work this tool aims to support
- The open data community maintaining WHO, DHS, and NHFR datasets

---

*Built with care. For every Nigerian mother who deserves better.*
