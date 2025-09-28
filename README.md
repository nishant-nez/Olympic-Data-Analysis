# [🏅 Olympic Data Analysis — 120 Years of History 🔗](https://olympic-analysis.nishantkhadka.com.np/)

This project analyzes the dataset **“120 years of Olympic history: athletes and results”** using Python and provides an interactive **Streamlit dashboard** for exploring insights.

The project is divided into two main components:

1. **Jupyter Notebook (`olympic-analysis.ipynb`)** — Data preprocessing, EDA, and feature engineering.
2. **Streamlit Application (`app.py` + `helper.py` + `preprocessor.py`)** — Interactive UI for analyzing medal tallies, country-level performance, athlete trends, and more.

---

## [📊 Dataset 🔗](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results/)

- **athlete_events.csv** — Contains athlete-level details: Name, Sex, Age, Height, Weight, Team, NOC, Games, Year, City, Sport, Event, Medal.
- **noc_regions.csv** — Mapping of NOC codes to country/region names.

Both datasets are merged to enrich athlete data with region information.

---

## 🧠 What the Notebook Does

The notebook `olympic-analysis.ipynb` performs the following steps:

1. **Data Loading & Cleaning**

   - Loaded `athlete_events.csv` and `noc_regions.csv`.
   - Merged datasets on `NOC` to map athletes to regions.
   - Cleaned missing values and standardized columns.

2. **Feature Engineering**

   - Created features such as total medals per athlete/country.
   - Added columns for age distribution, gender distribution, height, and weight analysis.

3. **Exploratory Data Analysis (EDA)**

   - Analyzed overall participation trends across **years, nations, athletes, and sports**.
   - Studied **gender participation** across decades.
   - Investigated **age distribution of medal winners**.
   - Looked at **country-wise dominance** in sports.
   - Identified **most successful athletes** across different disciplines.
   - Used **visualizations** (matplotlib, seaborn, plotly) for trends and distributions.

4. **Preparation for Streamlit**

   - Exported clean processed data to be used by the Streamlit dashboard.
   - Utility functions (in `helper.py`) were designed for:
     - Fetching medal tallies by year/country
     - Tracking nation participation over time
     - Country vs. Event heatmaps
     - Athlete success by sport/country
     - Men vs. Women participation

---

## 🌐 Streamlit Application

The `app.py` file builds a **Streamlit dashboard** with a sidebar navigation menu. Users can explore:

### 1. **Medal Tally**

- View medal counts by **year** and/or **country**.
- Interactive filters allow comparison between countries and editions.

### 2. **Overall Analysis**

- High-level statistics: # of editions, host cities, sports, events, athletes, nations.
- Visualizations:
  - Nations, events, athletes over time (line charts).
  - Heatmap of sports vs. events across years.
  - List of most successful athletes.

### 3. **Country-wise Analysis**

- Select a country to see:
  - Medal tally over the years.
  - Heatmap of performance across sports/events.
  - Top 10 athletes from that country.

### 4. **Athlete-wise Analysis**

- Distribution of athlete ages (overall and medal-specific).
- Age distributions across different sports for gold medalists.
- Height vs. Weight scatterplots across sports (segmented by medal type and gender).
- Male vs. Female participation trends over the years.

---

## 🛠️ Tech Stack

- **Python**
- **Pandas, NumPy** — Data manipulation
- **Matplotlib, Seaborn, Plotly** — Visualization
- **Streamlit** — Interactive dashboard UI

---

## ⚙️ Installation & Running Locally

### 1. Clone the Repository

```bash
git clone https://github.com/nishant-nez/Olympic-Data-Analysis
cd Olympic-Data-Analysis
```

### 2. Create & Activate Virtual Environment

- **Windows (PowerShell)**:
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  ```
- **macOS/Linux**:
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Add Dataset

Place the CSV files inside a `data/` folder (download [here](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)):

```
data/
├── athlete_events.csv
└── noc_regions.csv
```

### 5. Run Streamlit App

```bash
streamlit run app.py
```

Then open the provided URL (e.g., `http://localhost:8501`) in your browser.

---

## 📁 Project Structure

```
├── olympic-analysis.ipynb     # Notebook with preprocessing + EDA
├── app.py                     # Streamlit app (main dashboard)
├── helper.py                  # Helper functions for data analysis
├── preprocessor.py            # Filter, merge and one hot encode the data
├── requirements.txt           # Dependencies
├── data/
│   ├── athlete_events.csv     # Dataset (not tracked on GitHub)
│   └── noc_regions.csv        # Dataset (not tracked on GitHub)
└── README.md
```

---

## 🚀 Future Improvements

- Add medal prediction models.
- Enhance visualizations with interactive filters.

---

## 📸 Screenshots

![Overall Tally](images/overall-tally.png)
![Overall Analysis](images/overall-analysis.png)
![Country Wise Analysis](images/country-wise-analysis.png)
![Athlete Wise Analysis](images/athlete-wise-analysis.png)

---

## 👨‍💻 Author

Nishant Khadka
