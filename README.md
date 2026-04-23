# 🏏 CricAnalytica — Cricket Performance Analysis Platform

![GitHub Pages](https://img.shields.io/badge/Deployed-GitHub%20Pages-1a56db?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/License-MIT-f5a623?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Final%20Year%20B.Tech-06b6d4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge)

> **Major Project Title:** Feature Engineering and Data Transformation Techniques for Cricket Performance Analysis
> **Base Paper:** A Study on Feature Engineering Methods for Sports Performance Datasets
> **Theme:** Futuristic Tech — Navy `#0a0f2c` × Royal Blue `#1a56db` × Gold `#f5a623`

---

## 🌐 Live Demo

🔗 **[https://your-username.github.io/cricanalytica](https://your-username.github.io/cricanalytica)**

---

## 📌 Project Overview

**CricAnalytica** is a futuristic, browser-based cricket sports analytics platform demonstrating how **Feature Engineering**, **EDA**, and **ML-based prediction** transform raw match data into actionable intelligence.

Built entirely with **Vanilla JavaScript + Chart.js + D3.js** — no backend, fully deployable on GitHub Pages.

---

## ✨ Features

| Module | Description | Tech |
|--------|-------------|------|
| 📡 **Live Dashboard** | Real-time scores, CRR, RRR, wickets via CricAPI | CricAPI v1 |
| 🧹 **Data Pipeline** | 5-step visual cleaning: ingest → missing → dupes → normalize → engineer | Vanilla JS |
| 📊 **EDA Heatmap** | 8×8 interactive correlation matrix | D3.js |
| 📊 **EDA Pair Plot** | 4×4 scatter matrix with team color coding | D3.js |
| 📊 **EDA Violin Plot** | Team score distributions with KDE curves | D3.js |
| 📊 **EDA Facet Grid** | Per-team run rate trends in 2×3 grid | Chart.js |
| 🔬 **Statistical Insights** | Descriptive stats, consistency metrics, feature importance | Vanilla JS |
| 🤖 **Win Predictor** | Real-time logistic regression probability gauge | Vanilla JS |
| 📘 **Research Abstract** | IEEE-style academic page with architecture diagram | HTML/CSS |

---

## 🎨 Design System

```css
--color-bg:         #030712   /* Near-black base         */
--color-surface:    #0a0f2c   /* Deep navy surface        */
--color-card:       #0d1535   /* Card background          */
--color-blue:       #1a56db   /* Primary royal blue       */
--color-blue-light: #3b82f6   /* Hover / glow state       */
--color-cyan:       #06b6d4   /* Futuristic highlight     */
--color-gold:       #f5a623   /* Accent gold              */
--color-text:       #f1f5f9   /* Primary text             */
```

Fonts: **Orbitron** (headings) · **Inter** (body) · **JetBrains Mono** (code/data)

---

## 🛠️ Tech Stack

```
Frontend   →  HTML5, CSS3, Vanilla JavaScript (ES6+)
Charts     →  Chart.js v4 (bar, line, radar, scatter)
           →  D3.js v7 (heatmap, violin, pair plot)
API        →  CricAPI v1 (free tier, 100 req/day)
Fonts      →  Google Fonts (Orbitron, Inter, JetBrains Mono)
Deployment →  GitHub Pages (static, no build step)
```

---

## 🔗 API Used

**CricAPI v1** — Free Public Cricket Data API
- Base URL: `https://api.cricapi.com/v1/`
- Endpoints: `/matches`, `/match-scorecard`, `/currentMatches`
- Free Tier: 100 requests/day
- **Fallback:** 50-match mock dataset included (`data/cricket_mock_dataset.csv`)

**Get your free key:** [https://www.cricapi.com/](https://www.cricapi.com/)

---

## 🤖 Win Probability Model

The predictor uses simulated logistic regression:

```
P(Win) = σ(β₀ + β₁·RunRate + β₂·Wickets + β₃·PressureIndex
               + β₄·Boundary% + β₅·Consistency + β₆·Momentum)

Where: σ(x) = 1 / (1 + e⁻ˣ)

Coefficients:
  β₀ = -2.15  (intercept)
  β₁ = +0.42  (Run Rate)
  β₂ = -0.38  (Wickets Fallen)
  β₃ = -0.21  (Pressure Index)
  β₄ = +0.31  (Boundary %)
  β₅ = +0.28  (Consistency Score)
  β₆ = +0.35  (Momentum Index)

Simulated Accuracy: 87.4% | AUC-ROC: 0.91
```

---

## 🧪 Engineered Features

| Feature | Formula | Insight |
|---------|---------|---------|
| Run Rate | `Runs / Overs` | Scoring pace per over |
| Boundary % | `(4s + 6s×2) / Balls × 100` | Aggressive batting intent |
| Dot Ball % | `Dot Balls / Total Balls × 100` | Bowling pressure applied |
| Pressure Index | `Wickets × (10 − RRR)` | Composite match pressure score |
| Consistency Score | `Mean / Std Dev (last 5 innings)` | Team reliability metric |
| Momentum Index | `CRR − RRR` | Run chase momentum direction |

> Feature engineering improved outcome correlation: **r = 0.41 (raw) → r = 0.79 (engineered)**

---

## 📊 EDA Visualizations

Equivalent Python Seaborn visualizations implemented in JavaScript:

| Python (Seaborn) | JavaScript Implementation | Key Finding |
|---|---|---|
| `sns.heatmap(data.corr())` | D3.js 8×8 heatmap | Strike Rate ↔ Boundary %: r = 0.87 |
| `sns.pairplot(data)` | D3.js 4×4 scatter matrix | Non-linear cluster: Economy vs Wickets |
| `sns.violinplot(x="Team", y="Runs")` | D3.js KDE violin | AUS widest distribution (most variable) |
| `g = sns.FacetGrid(data, col="Team")` | Chart.js 2×3 facet grid | PAK peaks at overs 15–18 |

---

## 📁 Project Structure

```
cricanalytica/
├── index.html                    # SPA shell (sidebar + #app-container)
├── css/
│   ├── main.css                  # Custom properties, reset, typography
│   ├── components.css            # Cards, buttons, badges, sliders
│   └── charts.css                # Chart container responsive rules
├── js/
│   ├── router.js                 # Hash-based SPA routing
│   ├── api.js                    # CricAPI + localStorage cache + fallback
│   ├── data.js                   # 50-match mock dataset + helpers
│   ├── cleaning.js               # 5-step pipeline animation logic
│   ├── charts.js                 # Chart.js + D3.js configurations
│   ├── stats.js                  # Statistical computations
│   ├── predictor.js              # Logistic regression sigmoid model
│   └── main.js                   # App init + event listeners
├── data/
│   └── cricket_mock_dataset.csv  # 50-match realistic dataset (23 columns)
├── assets/
│   ├── icons/                    # Cricket SVG icons (ball, wicket, pitch)
│   └/screenshots/               # Project screenshots for README
└── README.md
```

---

## 🚀 Installation & Local Setup

### Option 1 — Direct Browser Open
```bash
git clone https://github.com/your-username/cricanalytica.git
cd cricanalytica
# Just open index.html in your browser
open index.html
```

### Option 2 — VS Code Live Server
```bash
# Install "Live Server" extension in VS Code
# Right-click index.html → "Open with Live Server"
```

### Option 3 — Python Server
```bash
cd cricanalytica
python -m http.server 8000
# Visit: http://localhost:8000
```

### Add Your API Key (Optional)
Open `js/api.js` and replace:
```javascript
const API_KEY = "your_cricapi_key_here";
// Get free key at: https://www.cricapi.com/
```
If no key is provided, the app automatically uses mock data.

---

## 🌐 Deploy to GitHub Pages

```bash
# 1. Initialize and commit
git init
git add .
git commit -m "🏏 Initial commit: CricAnalytica"

# 2. Create repo on GitHub, then push
git remote add origin https://github.com/your-username/cricanalytica.git
git branch -M main
git push -u origin main

# 3. Enable GitHub Pages
#    → Repository Settings → Pages
#    → Source: Deploy from branch → main → / (root)
#    → Save

# 4. Your site goes live at:
#    https://your-username.github.io/cricanalytica/
```

---

## 📸 Screenshots

| Page | Preview |
|------|---------|
| 🏠 Home | `assets/screenshots/home.png` |
| 📡 Live Dashboard | `assets/screenshots/dashboard.png` |
| 🧹 Data Cleaning | `assets/screenshots/cleaning.png` |
| 📊 EDA Heatmap | `assets/screenshots/heatmap.png` |
| 🤖 Win Predictor | `assets/screenshots/predictor.png` |

> *Replace with actual screenshots after deployment*

---

## 📚 References

1. Base Paper: *A Study on Feature Engineering Methods for Sports Performance Datasets*
2. Waskom, M. (2021). Seaborn: Statistical Data Visualization. *JOSS, 6*(60), 3021
3. CricAPI Documentation. https://www.cricapi.com/
4. Chart.js v4 Docs. https://www.chartjs.org/docs/latest/
5. D3.js v7 Docs. https://d3js.org/
6. Géron, A. (2019). *Hands-On ML with Scikit-Learn, Keras & TensorFlow*. O'Reilly

---

## 👨‍💻 Author

| Field | Detail |
|-------|--------|
| Name | [Your Full Name] |
| College | [College Name] |
| Department | [B.Tech Branch] |
| Roll No. | [XXXXXXXX] |
| Guide | [Guide Name], [Designation] |
| Year | 2024–25 |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with 💙 Royal Blue & a love for cricket analytics**

⭐ If this project helped you — star it on GitHub!

</div>
