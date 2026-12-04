# VisQuill · Geo-Analytics Studio

An interactive geographic data visualization and visual analytics studio built with **ArcGIS Maps SDK for JavaScript** and **D3.js**. Following Ben Shneiderman's Visual Information-Seeking Mantra (*"Overview first, zoom and filter, then details on demand"*), the studio links an interactive geospatial map with seven synchronized statistical views, three focus+context optical lenses, and an adaptive perceptual engine.

🔗 **Live Application:** [https://nour226.github.io/visquill-geoanalytics/](https://nour226.github.io/visquill-geoanalytics/)

![VisQuill Geo-Analytics Studio Preview](preview.png)

---

## Core Features

### 1. Interactive Geospatial Map & Tri-Mode Focus+Context Lenses
* **Map Layers & Basemaps:** Switch between **Uniform Points**, **Proportional Circles** (area-encoded via $\sqrt{\text{value}}$ scale bounded by visual angle $[0.3^\circ, 1.2^\circ]$), and **Kernel Heatmap** (`YlOrRd`), paired with **Streets**, **Satellite**, or **Topographic** basemaps.
* **Three Focus+Context Lenses:**
  * **VisQuill Radial Loupe (`L`):** Draggable, scrollable, and resizable concentric radial lens (`×3` zoom, `r = 130 km` default) displaying local **Population**, **Unemployment**, **Regions · share**, and **Lens vs. country** comparisons around the cursor.
  * **Cartesian Fisheye Lens (`F`):** Sarkar & Brown rectangular distortion lens magnifying dense spatial clusters while preserving surrounding geographic context.
  * **Excentric Labels (`E`):** Dynamically resolves overlapping point labels inside the focus aperture using non-overlapping radial callouts and leader lines.
* **Pin & Extent Controls:** Pin/unpin the lens in place (`P`), adjust distortion/zoom (`[` / `]`), and enforce data-driven zoom constraints (`[4 … 10]`) with locked rotation.

### 2. Seven Synchronized Statistical Views
Selecting or hovering over any marker on the map or mark in a chart highlights the unit across all views and synchronizes the active selection:
1. **Bar Chart:** Zero-baselined length encoding; automatically switches to horizontal orientation on compact screens or when units $> 12$.
2. **Scatter Plot:** Quantity vs. Unemployment using common position scales (with automatic log X-axis when range $> 10\times$), median quadrant dividers, and selective extreme/active labels.
3. **Ranked Lollipop:** Sorted Cleveland dot-and-stem plot along a common aligned scale with median reference.
4. **Pie Chart (`7 + Other`):** Part-to-whole quantity share capped at 7 slices plus an aggregated `"Other"` slice to respect perceptual hue limits, accompanied by exact numerical shares.
5. **Treemap:** Hierarchical `Region ▸ Unit` containment encoding part-to-whole quantity across all 18–30 units simultaneously.
6. **2D Bubble Chart:** Multivariate overview encoding Unemployment (X), Quantity (Y), and the active indicator (Area).
7. **Proximity Graph:** Force-directed topological network linking units within a data-driven great-circle (Haversine) distance threshold plus nearest-neighbor links so isolated Saharan provinces remain connected.

### 3. Adaptive Perceptual & Ergonomic Telemetry
* **Real-Time Viewport & Viewing-Distance Engine:** Dynamically computes viewing distance ($D = 60\text{ cm}$ desktop / $35\text{ cm}$ touch), minimum label size ($\ge 0.35^\circ \rightarrow 14\text{px}$), marker diameter bounds ($11.9\text{–}47.5\text{px}$), and touch target sizes ($\ge 36\text{px}$).
* **Hue Guardrail (`≤ 10 Hues`):** Automatically applies region hues or a `9 hues + Other` / sequential ramp whenever unit count exceeds 10 (Healey & Enns).
* **Theme & Motion Adaptation:** Supports **Auto**, **Light**, and **Dark** themes alongside `prefers-reduced-motion` detection.
* **Custom Kaggle CSV Upload :** Load custom spatial CSV files directly in the browser, plus one-click high-resolution **PNG export** of any statistical view.
* **Built-In Methodology Drawer:** Includes the visual-variable **Justification Table**, **Three Lenses** breakdown, and data citations.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| **`L`** | Toggle **VisQuill radial loupe** |
| **`F`** | Toggle **Fisheye lens** |
| **`E`** | Toggle **Excentric labels** |
| **`P`** | **Pin / unpin** the active lens |
| **`[` / `]`** | Decrease / increase lens distortion or zoom |
| **`T`** | Open / close **Lens settings** |
| **`←` / `→`** | Step sequentially through geographic units |
| **`C`** | Toggle **Settings & Controls** drawer |
| **`K`** | Toggle **KPI Summary** ribbon |
| **`Esc`** | Clear active selection |

---

## Data Sources & Attribution
* **Algeria · 18 Wilayas (Default):**
  * **Population:** RGPH 2008 census (ONS) via Kaggle [*Algerian provinces by population*](https://www.kaggle.com/) (`abdelhadik`).
  * **Coordinates:** Chef-lieu administrative centres via [`Mohamed-gp/algeria_69_wilayas`](https://github.com/Mohamed-gp/algeria_69_wilayas) (MIT License).
  * **Unemployment Rates:** Illustrative regional figures (`8.5%` in Ghardaïa to `13.8%` in Djelfa; median `11.8%`).
* **India · 20 states (CMIE 2019–2020):**
*  **Source:** Kaggle 'Unemployment in India' (gokulrajkmv) — CMIE monthly data 2019–2020, averaged per state with d3.rollup.
* **Custom Datasets:** Supports user-uploaded CSV datasets via `d3.csvParse`.

---

## Tech Stack
* **Geospatial Engine:** ArcGIS Maps SDK for JavaScript
* **Visualization & Geometry:** D3.js v7
* **Deployment:** Static single-page web application hosted on GitHub Pages
