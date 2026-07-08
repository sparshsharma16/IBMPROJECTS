#  House Price Prediction using Machine Learning

## 📌 Overview

This project predicts house prices using the California Housing dataset. It demonstrates the complete Machine Learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and comparison of different regression algorithms.

The project was developed using Jupyter Notebook as part of my Machine Learning learning journey.

---

## 📂 Dataset

**Dataset:** California Housing Dataset

**Target Variable:**
- `median_house_value`

### Features

- Longitude
- Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity

---

## 🛠️ Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Exploratory Data Analysis (EDA)

The following visualizations were created to understand the data:

- Distribution of House Prices (Histogram)
- Median Income vs House Price (Scatter Plot)
- Correlation Heatmap

---

## 🧹 Data Preprocessing

- Checked dataset information
- Handled missing values
- Converted categorical values using `pd.get_dummies()`
- Selected features and target variable
- Split the dataset into training and testing sets
- Applied `StandardScaler`

---

## 🤖 Machine Learning Models

Three regression models were trained and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Random Forest Regressor achieved the best performance and was selected as the final model.

---

## 📈 Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📋 Project Workflow

1. Import Libraries
2. Load Dataset
3. Explore Dataset
4. Perform EDA
5. Data Cleaning
6. Feature Engineering
7. Train-Test Split
8. Feature Scaling
9. Train Models
10. Compare Models
11. Evaluate Models
12. Predict House Prices

---



## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run all cells from top to bottom.

---


## 📌 Results

The performance of all three regression models was compared using the R² Score.

| Model | Performance |
|--------|-------------|
| Linear Regression | Good |
| Decision Tree Regressor | Better |
| Random Forest Regressor | Best |

Random Forest Regressor produced the highest R² Score and was selected as the final model.

---

## 🎯 Skills Demonstrated

- Python Programming
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Engineering
- Feature Scaling
- Regression Models
- Model Evaluation
- Model Comparison



Machine Learning | Python | Data Science

---

⭐ If you found this project helpful, feel free to star this repository.
