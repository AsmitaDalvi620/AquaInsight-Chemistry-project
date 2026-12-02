# 💧 AquaInsight

**AI-Based Water Quality Analysis & Pollution Fingerprinting**

A first-year ChemTech research project that combines analytical chemistry, K-Means clustering, and a Random Forest model in an interactive Streamlit dashboard. It analyzes **3,276 water samples** across **9 physicochemical parameters** and explains the chemistry behind every result.

🔗 **Live demo:** `[https://aquainsight-chemistry-project-3chxzoxtfvrkwgemzchgeb.streamlit.app/]`

## ✨ Features

The dashboard has four tabs:

1. **🧪 Chemistry Guide**: the 9 parameters (pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic Carbon, Trihalomethanes, Turbidity) with WHO/BIS safe limits and why each matters.
2. **🔬 Sample Explorer & Spikes**: dataset audit, per-sample inspector, safe-limit failure rates, and anomaly detection (164 extreme-spike samples).
3. **🧬 3D Pollution Fingerprints**: pick any sample to see it in an interactive 3D plot, a 9-axis radar chart, a severity rating, and a recommended treatment process.
4. **🤖 Live AI Simulator**: adjust 9 sliders or use presets (Clean Tap Water, Hard Groundwater, Industrial Runoff) to get a Potable / Non-Potable prediction with confidence and a list of violated limits.

## 🛠 Tech Stack

Python · Streamlit · pandas · NumPy · scikit-learn (Random Forest, K-Means) · Plotly · Matplotlib · Seaborn · joblib

## ⚙️ Installation & Usage

```bash
git clone https://github.com/<your-username>/aquainsight.git
cd aquainsight
pip install -r requirements.txt
streamlit run app.py
```

Keep all data files, images, and `.pkl` files in the same folder as `app.py`.

To regenerate the summary statistics, correlation heatmap, and fingerprint outputs:

```bash
python member3_fix.py
```

## 📁 Project Structure

```
├── app.py                 # Main Streamlit app
├── tab3_3d.py             # 3D fingerprinting tab
├── member3_fix.py         # Stats, heatmap & clustering script
├── requirements.txt
├── cleaned_water_data.csv # Cleaned dataset (3,276 samples)
├── rf_model.pkl           # Trained Random Forest model
├── model_columns.pkl      # Feature order for the model
└── *.csv / *.png / *.jpeg # Analysis outputs and charts
```

## 🔬 How It Works

1. **Clean** the data and compute summary statistics and correlations.
2. **Audit** each sample against WHO/BIS safe limits.
3. **Detect anomalies**: 164 samples (about the top 5%) flagged as extreme spikes.
4. **Fingerprint** samples with K-Means (k = 3) on standardized features:

| Group | Signature | Suggested treatment |
|---|---|---|
| 🔵 Cloudy & Chlorinated Surface Water | High turbidity and chloramines | Coagulation, flocculation, filtration |
| 🟠 High-Salt & Mineral Runoff Water | Very high dissolved solids | Reverse osmosis, ion exchange |
| 🟢 Hard & Alkaline Groundwater | High pH and hardness | Lime-soda softening, zeolite ion exchange |

5. **Predict** potability with a Random Forest classifier.

## 📊 Results

| Metric | Value |
|---|---|
| Dataset | 1,278 potable / 1,998 non-potable |
| Model accuracy | 66.9% (656-sample test set) |
| Unsafe water caught (recall) | 89.5% |
| Safe water caught (recall) | 31.6% |

pH, Sulfate, and Hardness are the most important features, though importance is fairly evenly spread across all 9.

## ⚠️ Limitations

- Accuracy is moderate, so this is a learning and screening tool, **not a substitute for laboratory testing**.
- Many samples exceed the displayed limits (for example, Solids in almost all of them), so the dataset's scale likely differs from real drinking water.
- Fingerprint groups come from unsupervised clustering, and their names are interpretive labels.

## 👥 Team

Member 1: Sradha Saiju
Member 2: Asmita Dalvi
Member 3: Palak Baldota
Member 4: Mrudula Mhaske
Member 5: Jay
