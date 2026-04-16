# 🏠 Housing Data Exploratory Data Analysis (EDA)

This project performs **Exploratory Data Analysis (EDA)** on a housing dataset to understand the key factors influencing house prices.

---

## 📌 Project Overview

The goal of this project is to analyze housing data and uncover relationships between features such as:

* Square footage
* Number of bedrooms
* Bathrooms
* Condition and view
* Year built / renovated

Using visualization and correlation analysis, we identify trends that impact housing prices.

---

## 📂 Dataset Information

* **Total Records:** 4600
* **Total Features:** 18

### 🔑 Key Columns:

* `price` → Target variable (House price)
* `sqft_living` → Living area size
* `bedrooms`, `bathrooms` → House configuration
* `floors`, `condition`, `view` → Property characteristics
* `yr_built`, `yr_renovated` → Age-related features

---

## 🧹 Data Preprocessing

The following steps were performed:

* Removed non-relevant columns:

  * `date`, `street`, `city`, `statezip`, `country`
* Handled missing values using:

  * **Median imputation** for numerical columns
* Verified dataset structure using:

  * `.info()`, `.shape`, `.columns`

---

## 📊 Exploratory Data Analysis

### 1️⃣ Price vs Living Area

* Scatter plot showing relationship between:

  * `sqft_living` and `price`
* Colored by number of bedrooms

👉 Insight: Larger houses tend to have higher prices.

---

### 2️⃣ Bedrooms vs Price

* Scatter plot of:

  * `bedrooms` vs `price`

👉 Insight: Price generally increases with number of bedrooms, but with variability.

---

### 3️⃣ Correlation Heatmap

* Heatmap visualization of all numerical features
* Helps identify strongest predictors of price

👉 Key observations:

* `sqft_living` has strong positive correlation with price
* `sqft_above` also contributes significantly
* Some features show weak or minimal correlation

---

## 📈 Key Insights

* 📌 **Size matters most** — larger living area strongly increases price
* 📌 Bedrooms influence price but not as strongly as square footage
* 📌 Renovation and condition have moderate impact
* 📌 Some features (like lot size) may not strongly affect price

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas
* Matplotlib
* Seaborn

---

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/housing-eda.git
cd housing-eda
```

2. Install dependencies:

```bash
pip install pandas matplotlib seaborn
```

3. Run the notebook:

```bash
jupyter notebook
```

---

## 📌 Future Improvements

* Add feature engineering
* Apply regression models for prediction
* Handle outliers more robustly
* Perform advanced visualizations

---

## 📬 Contact

Feel free to reach out for feedback or suggestions!

---
