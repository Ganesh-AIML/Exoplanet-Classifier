<p align="center">
  <b>Architected with ❤️ by Team Pioneer</b>
</p>

# 🚀 Exoplanet Detection & Habitability Classification

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0-green?style=for-the-badge&logo=flask&logoColor=white)
![ML](https://img.shields.io/badge/Model-XGBoost-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Maintained-red?style=for-the-badge)

> **An AI/ML-powered system for discovering & analyzing exoplanets using NASA's Kepler (KOI) & TESS (TOI) datasets.**

---

## 🔭 Overview


This project presents an **Automated Exoplanet Detection System** that bridges the gap between complex astronomical data and public interpretability. Built on **NASA's Kepler & TESS datasets**, the model classifies celestial objects as **Habitable** or **Non-Habitable** while providing deep interpretability metrics via an interactive web dashboard.

### ✨ Key Features

- 🪐 **Advanced Detection** - Classifies exoplanets with high precision using state-of-the-art ML algorithms
- 📊 **Rich Visualization** - Interactive charts for habitability metrics, feature distributions, and orbital dynamics
- 📁 **Custom Data Support** - Upload and analyze your own CSV datasets seamlessly
- 🧠 **Model Explainability** - SHAP & LIME integrations to explain *why* a planet is classified as habitable
- 🔁 **Adaptive Learning** - Dynamic model retraining capability with new data inputs
- 🌐 **Web Interface** - Intuitive dashboard for real-time predictions and analysis

---

## ⚙️ System Architecture

Our pipeline transforms raw astronomical data into actionable insights through a multi-stage process:

```mermaid
graph TD
    A[📡 NASA Datasets] -->|Ingest KOI & TOI| B(🧹 Data Cleaning)
    B --> C{⚙️ Feature Engineering}
    C -->|Extract| D[Radius, Flux, Temp, Gravity]
    D --> E[🤖 Model Training XGBoost/RF]
    E --> F[💾 Serialize .pkl Model]
    F --> G[🌐 Flask Backend]
    G --> H[🖥️ Interactive Web UI]
```

### 🔄 Workflow Pipeline

1. **Data Ingestion** - Automated fetching from NASA's Kepler and TESS archives
2. **Preprocessing** - Cleaning, normalization, and feature extraction
3. **Model Training** - XGBoost ensemble with hyperparameter optimization
4. **Prediction & Analysis** - Real-time classification with confidence scores
5. **Visualization** - Interactive charts and explainability reports

---

## 📂 Datasets

We combine data from two of NASA's most successful planet-hunting missions:

| Dataset | Full Name | Purpose |
| :--- | :--- | :--- |
| **KOI** | Kepler Objects of Interest | Primary source of planetary candidates. |
| **TOI** | TESS Objects of Interest | New candidates from the Transiting Exoplanet Survey Satellite. |

---

## 🛠 Data Pipeline

### Preprocessing

- ✅ **Null Handling:** Removal of inconsistent records
- ✅ **Normalization:** Scaling numerical ranges for model stability
- ✅ **Label Encoding:** Converting categorical classifications
- ✅ **Outlier Detection:** Statistical filtering of anomalous data points

### 🔑 Key Features Used

The model relies on specific stellar and planetary parameters:

- `orbital_period_days`
- `planetary_radius_earth_radii`
- `insolation_flux_earth_flux`
- `equilibrium_temperature_k`
- `stellar_surface_gravity`

---

## 📊 Visualizations

Our dashboard includes **7+ custom visualizations** to demystify the data:

1. 🌍 **Goldilocks Zone Plot**: Is the planet too hot, too cold, or just right?
2. 🌀 **Orbit Map**: Circular orbit simulation with habitability color-coding
3. ⭐ **Feature Constellation**: Radial plot of influential features
4. 🛰 **Planetary Profile**: Radar chart comparing candidates to **Earth**
5. 🧠 **SHAP Explainability**: Waterfall plots revealing model decision logic

---

## 🧰 Tech Stack

<p align="left">
<img src="https://img.shields.io/badge/Backend-Flask-000000?style=flat&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/ML-Scikit_Learn-F7931E?style=flat&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/Data-Pandas-150458?style=flat&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Vis-Plotly-3F4F75?style=flat&logo=plotly&logoColor=white" />
<img src="https://img.shields.io/badge/Frontend-HTML5%20%2F%20CSS3-E34F26?style=flat&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/Deployment-Render-46E3B7?style=flat&logo=render&logoColor=white" />
</p>

---

## 👥 Contributors

This project was developed by **Team Pioneer**.

| Team Member | Role | Key Contributions |
| :--- | :--- | :--- |
| *Ganesh Singh* | *Lead Developer & System Architect* | • End-to-End ML Pipeline Development<br>• Backend Logic & Flask Integration<br>• Core Algorithm Optimization<br>• System Integration & Deployment |
| *Nideesh Kayal* | Development Support | • Contributed feature-level enhancements<br>• Assisted during integration & refinement stages |
| *Yohaan Khan* | Concept Advisor & Technical Assistance | • Provided suggestions that supported decision making<br>• Helped in guiding development discussions and team flow |
| *Mansi More* | Research Lead & Content Documentarian | • Led research on exoplanetary datasets and NASA references<br>• Built structured documentation and scientific write-ups<br>• Helped bridge technical output into clear presentation material |
| *Gayatri* | Research & Analysis Contributor | • Assisted in understanding planetary parameters and habitability context<br>• Supported learning consolidation and documentation improvement<br>• Actively participated in research-oriented discussions |
| *Tanisha* | Research, Communication & Coordination Support | • Helped maintain team communication and task sync<br>• Contributed to research interpretation and summary notes<br>• Played a supportive role in collaborative workflow and delivery |

---

## 🔌 Local Setup

Follow these steps to get the project running on your machine.

**1. Clone the repository**

```bash
git clone https://github.com/Mansi-2703/exo_classifier.git
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the application**

```bash
python app.py
```

**4. Access the Dashboard**

Open your browser and navigate to:

```
http://localhost:5000
```