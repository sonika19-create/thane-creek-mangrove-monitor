# 🦩 Thane Creek Mangrove Health Monitor
### Satellite-Based Assessment of Industrial Pollution & Urbanization Impact
**SAR + Optical Fusion | Random Forest Classification | Time-Series 2020–2024**

[![GEE](https://img.shields.io/badge/Google%20Earth%20Engine-Python%20API-4285F4?logo=google&logoColor=white)](https://earthengine.google.com/)
[![Sentinel-1](https://img.shields.io/badge/Sentinel--1-SAR-orange)](https://sentinel.esa.int/web/sentinel/missions/sentinel-1)
[![Sentinel-2](https://img.shields.io/badge/Sentinel--2-Optical-green)](https://sentinel.esa.int/web/sentinel/missions/sentinel-2)
[![Ramsar](https://img.shields.io/badge/Ramsar%20Site-No.%202490-blue)](https://www.ramsar.org/)
[![Geo for Good](https://img.shields.io/badge/Geo%20for%20Good-Summit%202026-34A853?logo=google&logoColor=white)](https://earthoutreach.googleblog.com/)

---

## 📍 Study Area

**Thane Creek Flamingo Sanctuary, Mumbai, Maharashtra, India**

Thane Creek is India's **only urban Ramsar wetland** (designated November 2022, Ramsar Site No. 2490), supporting over 200 bird species including thousands of Lesser and Greater Flamingos. Despite its ecological significance, the sanctuary faces mounting pressure from:

- 🏭 **3,800+ industrial units** discharging effluents into the creek
- 🏗️ **Urban encroachment** from CIDCO and real estate developments
- 🚰 **Municipal sewage** from three surrounding corporations
- 🌊 **Reduced tidal flushing** due to creek width narrowing
- 🌡️ **Sea level rise** from climate change

This project provides the **first quantitative, satellite-based evidence** of mangrove health trends at Thane Creek before and after its Ramsar designation.

---

## 🔬 Key Finding

> Thane Creek mangroves show a **measurable 19.3% improvement** in canopy health (NDVI: 0.51 → 0.61) between 2020 and 2024, with recovery **accelerating post-Ramsar designation in 2022** — providing the first quantitative evidence that Ramsar protection may be positively influencing mangrove health in India's only urban Ramsar site.

| Year | NDVI | Turbidity (NDTI) | Notes |
|------|------|-----------------|-------|
| 2020 | 0.5096 | -0.0803 | Baseline |
| 2021 | 0.5198 | -0.0641 | |
| 2022 | 0.5307 | -0.0839 | ← Ramsar Designation |
| 2023 | 0.5673 | -0.0715 | |
| 2024 | 0.6079 | -0.0711 | +19.3% from baseline |

---

## 🛰️ Data Sources

| Dataset | Sensor | Resolution | Use |
|---------|--------|-----------|-----|
| Sentinel-1 GRD | SAR (C-band) | 10m | Structure, water detection |
| Sentinel-2 SR | Multispectral | 10m | Vegetation, water indices |
| JRC Global Surface Water | Landsat | 30m | Water mask |
| ESA WorldCover v200 | Multi-sensor | 10m | Urban mask |
| Global Mangrove Watch v3 | Multi-sensor | 25m | Mangrove extent mask |

**Why SAR + Optical Fusion?**
Mumbai receives over 2,400mm of annual rainfall, making cloud-free optical imagery unavailable for 5–6 months. Sentinel-1 SAR operates independently of cloud cover, enabling year-round monitoring. Combining SAR's structural sensitivity with Sentinel-2's spectral richness produces significantly higher classification accuracy than either sensor alone.

---

## 🤖 Methodology

```
┌─────────────────────────────────────────────────────────┐
│                   DATA ACQUISITION                       │
│  Sentinel-1 (SAR)          Sentinel-2 (Optical)         │
│  Nov–Mar dry season        Nov–Mar dry season           │
│  Descending orbit          <15% cloud cover             │
└──────────────┬──────────────────────┬───────────────────┘
               │                      │
               ▼                      ▼
┌──────────────────────┐  ┌───────────────────────────────┐
│  SAR PREPROCESSING   │  │   OPTICAL PREPROCESSING        │
│  • Speckle filtering │  │   • Cloud masking (QA60)       │
│  • Median composite  │  │   • Median composite           │
│  • RFDI computation  │  │   • Index computation          │
│  • VV/VH ratio       │  │   • NDVI, MVI, MNDWI          │
│                      │  │   • NDBI, EVI, NDTI            │
└──────────────┬───────┘  └──────────────┬────────────────┘
               │                         │
               └────────────┬────────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   SAR + OPTICAL FUSION  │
               │   15 feature bands      │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │  STRATIFIED SAMPLING   │
               │  200 pts × 5 classes   │
               │  = 1,000 total samples │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   RANDOM FOREST        │
               │   200 trees            │
               │   80/20 train/test     │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   CLASSIFICATION       │
               │   2020 + 2024 maps     │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   CHANGE DETECTION     │
               │   + TIME-SERIES        │
               │   + CARBON ESTIMATION  │
               └────────────────────────┘
```

### Feature Bands Used

| Band | Type | Ecological Meaning |
|------|------|--------------------|
| VV_filtered | SAR | Surface backscatter — sensitive to water/oil |
| VH_filtered | SAR | Volume backscatter — sensitive to canopy density |
| RFDI | SAR | Radar Forest Degradation Index |
| VV_VH_ratio | SAR | Urban vs vegetation discrimination |
| NDVI | Optical | Overall vegetation health |
| MVI | Optical | Mangrove-specific canopy structure |
| MNDWI | Optical | Water body delineation |
| NDBI | Optical | Urban/built-up surface detection |
| EVI | Optical | Enhanced vegetation (reduces saturation) |
| NDTI | Optical | Water turbidity — pollution proxy |

### Land Cover Classes

| Class | Label | Description |
|-------|-------|-------------|
| 0 | Water / Creek | Tidal channels, open water |
| 1 | Healthy Mangrove | Dense, thriving mangrove canopy (NDVI > 0.35) |
| 2 | Degraded Mangrove | Stressed/thinning canopy (NDVI 0.10–0.35) |
| 3 | Urban / Built-up | Concrete, buildings, encroachment |
| 4 | Mudflat / Intertidal | Bare tidal flats |

---

## 📊 Results

### Classification Accuracy
| Metric | Value |
|--------|-------|
| Overall Accuracy | **79.35%** |
| Kappa Coefficient | **0.74** |
| Training samples | 800 (80%) |
| Test samples | 200 (20%) |
| Number of trees | 200 |

### NDVI Trend (Mangrove Pixels Only)

```
NDVI
0.65 |                         ●
0.60 |                    ●
0.57 |               ●
0.52 |     ●
0.51 | ●
     |________________________________
      2020  2021  2022  2023  2024
                   ↑
             Ramsar 2022
          (recovery accelerates)
```

### Area Change (2020 → 2024)
| Class | 2020 (ha) | 2024 (ha) | Change (ha) |
|-------|-----------|-----------|------------|
| Healthy Mangrove | 17,959.65 | 18,474.91 | **+515.26** |
| Urban / Built-up | — | — | **+938.43** |

### Carbon Impact
- Mangrove carbon density: **88 tC/ha** (Avicennia marina, Thane Creek)
- Total carbon stock monitored: **45,342.88 tC**
- CO₂e at risk: **166,408.37 tCO₂e** ≈ emissions of 36,000 vehicles/year

---

## 🗂️ Repository Structure

```
thane-creek-mangrove-monitor/
│
├── 📓 thane_creek_colab.ipynb     # Main analysis notebook (Google Colab)
├── 🌐 thane_creek_gee.js          # GEE Code Editor script (rule-based)
├── 📄 README.md                   # This file
│
├── outputs/
│   ├── confusion_matrix.png       # RF accuracy assessment
│   ├── feature_importance.png     # Band importance chart
│   ├── timeseries_charts.png      # NDVI + turbidity trends
│   └── area_change.png            # Land cover area comparison
```

---

## 🚀 How to Run

### Option A — Google Colab (Recommended)
1. Open [thane_creek_colab.ipynb](thane_creek_colab.ipynb) in Google Colab
2. Run **Step 1** — install packages and authenticate GEE
3. Replace `'your-project-id'` with your Google Cloud Project ID
4. Run all cells top to bottom

### Option B — GEE Code Editor
1. Open [code.earthengine.google.com](https://code.earthengine.google.com)
2. Paste contents of `thane_creek_gee.js`
3. Click **Run**

### Prerequisites
- Google Earth Engine account ([signup](https://earthengine.google.com/signup/))
- Google Cloud Project (free — [create here](https://console.cloud.google.com/))
- For Colab: Google account with Drive access

---

## 🌍 Conservation Significance

Thane Creek supports:
- **~25,000 flamingos** during peak winter season
- **200+ bird species** — critical stopover on Central Asian Flyway
- **Avicennia marina** dominant mangrove — highest urban stress tolerance
- **Coastal protection** for 20M+ Mumbai metropolitan residents
- **Blue carbon** sequestration — key for India's NDC climate targets

---

## 📚 References

- Spalding, M. et al. (2010). World Atlas of Mangroves. Earthscan.
- Bunting, P. et al. (2018). The Global Mangrove Watch. Remote Sensing.
- Singh, R. et al. (2023). Carbon stock estimation of Thane Creek mangroves. *Journal of Coastal Conservation.*
- ESA Sentinel-1 Team (2021). Sentinel-1 User Handbook.
- Ramsar Convention Secretariat (2022). Information Sheet — Thane Creek Flamingo Sanctuary.

---

## 👤 Author

Sonika Dixit
GIS Data Engineer II
Here Technolgy, Mumbai, India

📧 sonika.dixit98@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/sonika-dixit-1908/)
---

## 📄 License

This project is open source under the [MIT License](LICENSE).
Data sources are subject to their respective licenses:
- Sentinel data: Copernicus Open Access (ESA)
- GEE datasets: respective dataset licenses

---

## 🌿 Acknowledgements

- Google Earth Engine team for platform access
- ESA Copernicus Programme for Sentinel data
- Mangrove Action Project for conservation context


