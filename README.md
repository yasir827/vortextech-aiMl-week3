# AI & ML Internship – Week 3

## Regression and Clustering using the Insurance Dataset

### Author
**Muhammad Yasir**

---

## Project Overview

This project was completed as part of the **AI & ML Internship – Week 3**. The objective was to apply both **Supervised Learning (Regression)** and **Unsupervised Learning (Clustering)** techniques using a real-world insurance dataset.

The project predicts medical insurance charges using regression models and groups customers into meaningful clusters using the K-Means algorithm.

---

## Dataset

- **Dataset:** Insurance Dataset
- **Source:** Kaggle
- **Records:** 1,338
- **Features:**
  - Age
  - Sex
  - BMI
  - Children
  - Smoker
  - Region
  - Charges (Target Variable)

---

## Objectives

### Regression
- Predict insurance charges using machine learning.
- Compare the performance of two regression models.
- Evaluate models using RMSE and R² Score.

### Clustering
- Apply K-Means clustering on numerical features.
- Determine the optimal number of clusters using the Elbow Method.
- Visualize customer clusters.

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Project Workflow

1. Import required libraries
2. Load the insurance dataset
3. Explore the dataset
4. Check missing values
5. Remove duplicate records
6. Encode categorical variables
7. Split data into training and testing sets
8. Train Linear Regression model
9. Train Random Forest Regressor
10. Evaluate models using RMSE and R² Score
11. Compare model performance
12. Standardize numerical features
13. Apply the Elbow Method
14. Train K-Means clustering model
15. Visualize customer clusters
16. Interpret clustering results

---

## Machine Learning Models

### Regression Models
- Linear Regression
- Random Forest Regressor

### Clustering Model
- K-Means Clustering

---

## Evaluation Metrics

### Regression
- Root Mean Squared Error (RMSE)
- R² Score

### Clustering
- Elbow Method (Inertia)
- Cluster Visualization

---

## Results

### Regression Performance

| Model | RMSE | R² Score |
|--------|------|---------|
| Linear Regression | **5957.61** | **0.8068** |
| Random Forest Regressor | **4628.27** | **0.8834** |

**Best Model:** Random Forest Regressor

---

### Clustering Results

- Features Used:
  - Age
  - BMI
  - Charges

- Data Scaling:
  - StandardScaler

- Optimal Number of Clusters:
  - **3** (determined using the Elbow Method)

The clusters represent groups of customers with similar insurance characteristics and medical costs.

---

## Visualizations

The notebook includes:

- Model Comparison Chart
- Actual vs Predicted Charges
- Elbow Method Plot
- Age vs Charges Cluster Plot
- BMI vs Charges Cluster Plot

---

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/vortextech-aiml-week3.git
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib scikit-learn kagglehub
```

3. Open the notebook in **Google Colab** or **Jupyter Notebook**.

4. Run all cells in sequence.

---

## Repository Structure

```
vortextech-aiml-week3/
│
├── Week3_Regression_Clustering_Insurance.ipynb
├── insurance.csv
├── README.md
```

---

## Conclusion

This project successfully demonstrates the complete machine learning workflow, including data preprocessing, regression modeling, model evaluation, clustering, visualization, and interpretation.

Among the regression models, **Random Forest Regressor** achieved the best performance with an **R² Score of 0.8834** and the lowest **RMSE of 4628.27**.

The **K-Means** algorithm grouped customers into **three meaningful clusters**, providing useful insights into customer segmentation based on age, BMI, and insurance charges.

