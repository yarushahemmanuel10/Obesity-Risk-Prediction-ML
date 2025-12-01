# Obesity Risk Prediction ML

## Project Overview
This project predicts the risk of obesity in individuals using a dataset of 2,111 survey responses. Features include demographic information, eating habits, and lifestyle factors. Machine learning models classify participants into obesity categories ranging from underweight to severe obesity.

The workflow includes data exploration, preprocessing, encoding, model training, evaluation, and feature importance analysis.

---

## Dataset
The dataset contains 2,111 records with 17 features and 1 target variable:

### Demographics
- **Gender** – Male/Female  
- **Age** – Years  
- **Height** – Meters  
- **Weight** – Kilograms  
- **family_history_with_overweight** – Yes/No  

### Eating Habits
- **highcal_intake** – Frequent high-calorie food consumption (Yes/No)  
- **veg_intake** – Frequency of vegetable consumption  
- **meals_daily** – Number of main meals per day  
- **snacking** – Eating between meals  
- **water_intake_daily** – Water intake per day  
- **track_cal_intake** – Whether calories are monitored  

### Lifestyle
- **SMOKE** – Smoker Yes/No  
- **physical_weekly** – Weekly physical activity  
- **tech_usage_daily** – Hours using technology  
- **alcohol_intake** – Frequency of alcohol consumption  
- **transport_mode** – Primary transport  

### Target
- **NObeyesdad** – Obesity category: `Insufficient_Weight`, `Normal_Weight`, `Overweight_Level_I/II`, `Obesity_Type_I/II/III`

---

## Key Steps

1. **Data Cleaning & Exploration**
   - Checked for missing values and duplicates.
   - Explored distributions and class balance.
   - Observed demographic and lifestyle distributions.

2. **Feature Engineering**
   - Calculated BMI and removed it to prevent data leakage.
   - Encoded ordinal features using `OrdinalEncoder`.
   - One-hot encoded nominal features like transport mode.

3. **Model Training & Evaluation**
   - Models used: Decision Tree, Random Forest.
   - Train-test split: 80%-20%.
   - Evaluation metric: F1 Score (`weighted`).
   - Random Forest achieved **F1 Score ~0.87**.

4. **Feature Importance**
   - Random Forest feature importance analysis to identify key contributors.

---

## Installation & Usage

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/Obesity-Risk-Prediction-ML.git
