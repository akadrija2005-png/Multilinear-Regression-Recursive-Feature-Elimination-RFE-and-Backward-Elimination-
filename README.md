# 🏠 Housing Price Prediction

**By Adrija Kundu** , 5th Semester, Computer Science & Engineering

> Predicting house prices with **Multiple Linear Regression**, using **RFE** and **Backward Elimination** to keep the most useful features.

## 🎯 Problem Statement
Develop a Multiple Linear Regression model that predicts the selling price of a house from its physical features, amenities, location and furnishing status.

## 📝 Description
House prices depend on many factors together, so judging a fair price by hand is difficult. This is a supervised regression problem where `price` is the target and 12 house attributes are the predictors. The data is explored and prepared, the most useful features are selected using RFE and Backward Elimination, and the model is evaluated on unseen data using R², MAE, MSE and RMSE. The final model can estimate the price of a new house from its details.

## 📊 Dataset
**545 houses** and **12 predictors**

| Type | Features |
|---|---|
| 🔢 Numeric | area, bedrooms, bathrooms, stories, parking |
| ✅ Yes/No | mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea |
| 🛋️ Category | furnishingstatus |

## 🛠️ Tech Stack
Python · pandas · numpy · matplotlib · seaborn · scikit-learn · statsmodels · Jupyter

## 🔄 Workflow
1. Explore the data
2. Encode categories, split 80/20 and scale the predictors
3. Select features with RFE and Backward Elimination
4. Check VIF and residuals
5. Evaluate on test data
6. Predict a house price

## 🏆 Results (test set)

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| All features | **0.653** | **970,043** | **1,324,507** |
| RFE + OLS (8 features) | 0.627 | 1,017,722 | 1,372,562 |

⭐ **Selected features:** area, bathrooms, stories, parking, basement, hotwaterheating, airconditioning, prefarea

## 💡 Key Insights
- **Area** and **bathrooms** have the strongest correlation with price.
- Air conditioning and preferred areas are linked with higher prices.
- The 8-feature model is simpler but slightly less accurate.
- Expensive houses tend to be underestimated, and residual assumptions are not fully met.

## 🚀 Future Improvements
- Predict log(price)
- Try Ridge and Lasso regression
- Try Random Forest
- Add exact location and property age

## 📁 Files

| File | Description |
|---|---|
| 📓 `Housing_Price_Prediction.ipynb` | Code, charts and insights |
| 🗃️ `Housing.csv` | Dataset |
| 📄 `README.md` | Project overview |

## ▶️ How to Run
Keep all files in the same folder.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn statsmodels
jupyter notebook Housing_Price_Prediction.ipynb
```

Then choose **Run all**. ☁️ In Google Colab, upload `Housing.csv` first.
