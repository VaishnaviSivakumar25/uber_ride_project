# 🚖 Uber Ride Data Analysis

## 📌 Project Overview

This project focuses on analyzing Uber ride data to extract meaningful insights such as ride patterns, duration, time gaps between rides, and user behavior trends.

The dataset contains details like ride start time, end time, category, distance, and purpose.

---

## 🎯 Objectives

* Analyze ride frequency across dates and time
* Calculate ride duration
* Identify day vs night ride patterns
* Compute time gap between consecutive rides
* Generate insights for better understanding of ride behavior

---

## 📂 Dataset

* File: `UberDataset.csv`
* Key Columns:

  * `START_DATE`
  * `END_DATE`
  * `CATEGORY`
  * `START`
  * `STOP`
  * `MILES`
  * `PURPOSE`

---

## ⚙️ Data Preprocessing

* Converted `START_DATE` and `END_DATE` to datetime format
* Extracted:

  * Date
  * Hour
  * Day/Night classification
* Sorted dataset by start time

---

## 🛠️ Feature Engineering

### ✅ 1. Ride Duration

* Calculated using:

  ```python
  uber['ride_duration'] = uber['END_DATE'] - uber['START_DATE']
  uber['ride_duration_min'] = uber['ride_duration'].dt.total_seconds() / 60
  ```

---

### ✅ 2. Day vs Night Rides

* Defined:

  * Day: 6 AM to 6 PM
  * Night: Otherwise

```python
uber['hour'] = uber['START_DATE'].dt.hour
uber['day_night'] = uber['hour'].apply(lambda x: 'Day' if 6 <= x < 18 else 'Night')
```

---

### ✅ 3. Date Extraction

```python
uber['date'] = uber['START_DATE'].dt.date
```

---

### ✅ 4. Time Gap Between Rides

* Calculated using next ride:

```python
uber = uber.sort_values('START_DATE')
uber['next_ride'] = uber.groupby('date')['START_DATE'].shift(-1)
uber['time_diff'] = (uber['next_ride'] - uber['START_DATE']).dt.total_seconds() / 60
```

---

## 📊 Analysis Performed

* Ride count per day
* Ride distribution (Day vs Night)
* Average ride duration
* Idle time (gap between rides)
* Distance vs duration relationship

---

## 📈 Key Insights

* Most rides occur during daytime
* Short rides are more frequent
* Idle time between rides varies significantly across days
* Certain days show peak ride activity

---

## 🧰 Tools & Libraries

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/uber-data-analysis.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

3. Run the notebook or script

---

## 📌 Future Improvements

* Add interactive dashboards (Power BI / Tableau)
* Predict ride demand using ML models
* Geo-analysis using maps

---

## 🙌 Conclusion

This project demonstrates how raw ride data can be transformed into actionable insights using data analysis techniques.

---

## 📎 Author

**Vaishnavi Sivakumar**
