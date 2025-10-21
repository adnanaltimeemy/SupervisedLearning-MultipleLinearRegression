# Multiple Linear Regression: Predicting Sales from Advertising Spend

## 📘 Project Overview
This project demonstrates the use of **Multiple Linear Regression** to predict product **sales** based on advertising spending across multiple media channels.  
It builds upon the concepts of simple regression and introduces multivariate analysis — a core topic in supervised machine learning.

The Jupyter Notebook `multiple_linear_regression.ipynb` includes all the steps from importing the data, performing exploratory data analysis, building the regression model, and interpreting its results.

---

## 🧩 Dataset Description

The dataset used is **`Advertising.csv`**, which contains data on advertising budgets and corresponding sales figures.

| Column Name | Description |
|--------------|-------------|
| `TV` | Advertising budget spent on TV (in thousands of dollars) |
| `Radio` | Advertising budget spent on radio (in thousands of dollars) |
| `Newspaper` | Advertising budget spent on newspaper (in thousands of dollars) |
| `Sales` | Product sales (in thousands of units) |

The goal is to predict **Sales** based on the spending across the three media channels.

---

## 🧠 Methodology

1. **Data Loading & Exploration**
   - Loaded dataset using `pandas`
   - Displayed summary statistics and data structure
   - Checked for missing or inconsistent data

2. **Exploratory Data Analysis (EDA)**
   - Plotted pairwise relationships between features using `seaborn`
   - Visualized correlations between TV, Radio, Newspaper, and Sales

3. **Model Building**
   - Defined independent variables (`TV`, `Radio`, `Newspaper`) and dependent variable (`Sales`)
   - Split data into training and testing sets using `train_test_split`
   - Built a **Multiple Linear Regression** model using `scikit-learn`

4. **Model Evaluation**
   - Calculated **R²**, **MAE**, **MSE**, and **RMSE**
   - Compared actual vs predicted sales values
   - Visualized regression results with scatter plots and residual analysis

---

## 📊 Results

Key insights from the notebook include:

- **TV and Radio advertising** have strong positive effects on sales  
- **Newspaper advertising** has minimal or negligible impact  
- The model achieves a high **R² value**, indicating a strong linear relationship between advertising spend and sales  
- Visualization plots show the regression fit and residual distribution

*(Exact metrics and plots are available in the notebook output.)*

---

## ⚙️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/adnanaltimeemy/multiple-linear-regression.git
cd multiple-linear-regression
```

### 2. Install dependencies
Ensure Python 3.8+ is installed, then run:
```bash
pip install -r requirements.txt
```

### 3. Open the Jupyter Notebook
```bash
jupyter notebook multiple_linear_regression.ipynb
```

---

## 🧰 Dependencies

This project requires the following Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`

---

## 📈 Example Output

Visualizations and outputs include:
- **Pair plots** showing feature correlations  
- **Predicted vs Actual Sales** scatter plot  
- **Residual plots** for model evaluation  
- **Regression coefficients and intercept** summary  

---

## 🧑‍💻 Author

**Adnan Altimeemy**  
Data Scientist   
Educational Data Science & Machine Learning Enthusiast

---

## 📄 License

This project is licensed under the **MIT License**.  
You may use, modify, and distribute this work with attribution.
