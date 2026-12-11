# 🛒 E-Commerce Customer Analytics

### Customer Churn Prediction | Customer Segmentation | Business Intelligence

An end-to-end **E-Commerce Customer Analytics** project that combines Python, Machine Learning and Power BI to transform e-commerce data into meaningful customer insights.

The project focuses on understanding customer behaviour, identifying potential customer churn, segmenting customers into meaningful groups and presenting analytical results through an interactive business intelligence dashboard.

---

## 📌 Project Overview

E-commerce businesses generate large amounts of customer, transaction, product and order-related data. However, extracting meaningful insights from this information is essential for understanding customer behaviour and improving business decisions.

This project uses the **Olist Brazilian E-Commerce Dataset** to explore customer analytics through data processing, machine learning and visualization.

The project focuses on three major areas:

- **Customer Churn Prediction:** Applying Logistic Regression to identify customers with potential churn behaviour.
- **Customer Segmentation:** Using K-Means clustering to group customers based on their characteristics.
- **Business Intelligence:** Using Power BI to present e-commerce analytics through an interactive dashboard.

## 🎯 Project Objectives

- Analyse e-commerce customer and transaction data.
- Prepare and transform raw datasets for machine learning.
- Develop a customer churn prediction model.
- Perform customer segmentation using K-Means clustering.
- Evaluate model performance and clustering quality.
- Generate structured analytical outputs.
- Visualize business insights through Power BI.

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and machine learning |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning algorithms |
| Matplotlib | Data visualization |
| Joblib | Saving and loading trained models |
| MySQL Connector | MySQL connectivity support |
| Power BI | Interactive analytics dashboard |
| VS Code | Development environment |

## 📂 Project Structure

```text
Ecommerce-Customer-Analytics/
│
├── data/
│   └── raw/
│       ├── olist_customers_dataset.csv
│       ├── olist_geolocation_dataset.csv
│       ├── olist_order_items_dataset.csv
│       ├── olist_order_payments_dataset.csv
│       ├── olist_order_reviews_dataset.csv
│       ├── olist_orders_dataset.csv
│       ├── olist_products_dataset.csv
│       ├── olist_sellers_dataset.csv
│       └── product_category_name_translation.csv
│
├── models/
│   ├── churn_logistic_regression.joblib
│   └── customer_kmeans_model.joblib
│
├── notebooks/
│   ├── churn_dataset.py
│   ├── churn_prediction.py
│   ├── customer_clustering.py
│   ├── evaluate_churn_model.py
│   ├── evaluate_churn_ranking.py
│   └── validate_clusters.py
│
├── outputs/
│   ├── customer_churn_dataset.csv
│   ├── customer_cluster_assignments.csv
│   ├── customer_cluster_profiles.csv
│   └── kmeans_evaluation.csv
│
├── E-Commerce_Analytics_Dashboard.pbix
├── requirements.txt
└── README.md
```

## ⚙️ Key Project Components

### 1. Customer Churn Prediction

**Algorithm: Logistic Regression**

This component focuses on identifying customers who may be at risk of becoming inactive.

Workflow:

1. Prepare the customer churn dataset.
2. Process the required customer information.
3. Train a Logistic Regression model.
4. Generate churn predictions.
5. Evaluate the prediction model.
6. Save the trained model using Joblib.

**Model file:** `churn_logistic_regression.joblib`

Related scripts:
- `churn_dataset.py`
- `churn_prediction.py`
- `evaluate_churn_model.py`
- `evaluate_churn_ranking.py`

### 2. Customer Segmentation

**Algorithm: K-Means Clustering**

Customer segmentation groups customers into clusters based on the features used in the clustering dataset.

Workflow:

1. Prepare customer-level analytical data.
2. Apply K-Means clustering.
3. Generate customer cluster assignments.
4. Create cluster profiles.
5. Evaluate clustering results.
6. Save the trained clustering model.

**Model file:** `customer_kmeans_model.joblib`

Related scripts:
- `customer_clustering.py`
- `validate_clusters.py`

### 3. Business Intelligence Dashboard

**Tool: Microsoft Power BI**

The project includes a Power BI dashboard (`E-Commerce_Analytics_Dashboard.pbix`) for visual exploration of e-commerce analytics.

The dashboard complements the Python-based machine learning workflow by providing a visual interface for exploring business data.

Open the `.pbix` file using Power BI Desktop.

## 📊 Generated Outputs

The `outputs/` directory contains the following analytical results:

| File | Description |
|---|---|
| `customer_churn_dataset.csv` | Prepared customer churn dataset |
| `customer_cluster_assignments.csv` | Customer-to-cluster assignments |
| `customer_cluster_profiles.csv` | Profiles summarizing customer clusters |
| `kmeans_evaluation.csv` | K-Means clustering evaluation results |

These files preserve intermediate and final analytical outputs for further examination and visualization.

## 🚀 Installation & Setup

### Prerequisites

- Python 3.9 or later
- Visual Studio Code
- Git
- Microsoft Power BI Desktop (for the dashboard)

### Step 1: Clone the Repository

```bash
git clone https://github.com/DiviData02/Ecommerce-Customer-Analytics.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Ecommerce-Customer-Analytics
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Prepare the Dataset

Download the Olist Brazilian E-Commerce Dataset and place the required CSV files inside:

```text
data/raw/
```

Ensure that the dataset filenames match the filenames expected by the Python scripts.

### Step 6: Run the Python Scripts

The repository contains separate scripts for churn dataset preparation, churn prediction, customer clustering and model evaluation.

Run the relevant scripts from the project root directory using:

```bash
python notebooks/churn_dataset.py
```

```bash
python notebooks/churn_prediction.py
```

```bash
python notebooks/customer_clustering.py
```

Run the evaluation and validation scripts as required:

```bash
python notebooks/evaluate_churn_model.py
```

```bash
python notebooks/evaluate_churn_ranking.py
```

```bash
python notebooks/validate_clusters.py
```

**Note:** Run the scripts in their required dependency order. The commands above represent the available script entry points; check their internal dependencies and expected input paths before executing them.

### Step 7: Open the Power BI Dashboard

Open:

```text
E-Commerce_Analytics_Dashboard.pbix
```

using Microsoft Power BI Desktop.

## 🧠 Machine Learning Models

| Model | Algorithm | Saved File |
|---|---|---|
| Customer Churn Prediction | Logistic Regression | `churn_logistic_regression.joblib` |
| Customer Segmentation | K-Means Clustering | `customer_kmeans_model.joblib` |

The trained models are serialized using Joblib for reuse.

## 💡 Expected Business Applications

The analytical workflow can support e-commerce businesses in:

- Identifying customers who may require retention strategies.
- Understanding different customer segments.
- Developing targeted marketing strategies.
- Exploring customer purchasing patterns.
- Supporting data-driven business decisions.

These are potential applications of the project rather than claims of measured business impact.

## 🔮 Future Enhancements

- Develop an interactive customer churn prediction interface.
- Experiment with additional classification algorithms.
- Improve customer segmentation through feature engineering.
- Add automated model performance reporting.
- Integrate Python-generated predictions directly into Power BI.
- Build a web-based analytics application using Streamlit.
