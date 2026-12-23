# 🌍 ExoLife AI – Exoplanet Habitability Prediction

## About the Project

ExoLife AI is a Machine Learning and Natural Language Processing (NLP) based project that aims to predict the potential habitability of exoplanets.

The project analyzes planetary and stellar characteristics such as mass, radius, orbital period, semi-major axis, and stellar temperature to identify planets that may have conditions suitable for life.

It combines Machine Learning techniques for habitability prediction with NLP techniques to analyze scientific research related to exoplanets.

**Note:** The project predicts potential habitability, not the actual presence of extraterrestrial life.

## Features

- Exoplanet data analysis and preprocessing.
- Exploratory Data Analysis (EDA) and visualization.
- Feature engineering and selection.
- Missing value handling.
- Multiple Machine Learning classification models.
- Class imbalance handling.
- Model evaluation and comparison.
- Feature importance analysis.
- Scientific text analysis using NLP (in progress).

## Dataset

**PHL Exoplanet Catalog**

Source: [Kaggle – PHL Exoplanet Catalog](https://www.kaggle.com/datasets/chandrimad31/phl-exoplanet-catalog)

- Total Records: 4,048
- Total Features: 112
- Target Column: `P_HABITABLE`

The original target contains three classes:

- `0` – Not potentially habitable
- `1` – Conservatively habitable
- `2` – Optimistically habitable

For binary classification, classes 1 and 2 are combined into a single potentially habitable class.

## Machine Learning Models

The following algorithms are used:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- Jupyter Notebook

## Project Structure

```text
ExoLife_AI/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── nlp/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_ml_models.ipynb
│   ├── 06_model_evaluation.ipynb
│   ├── 07_nlp_analysis.ipynb
│   ├── 08_combined_analysis.ipynb
│   └── 09_prediction.ipynb
│
├── src/
├── models/
├── reports/
│
├── requirements.txt
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd ExoLife_AI
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Download the dataset from Kaggle and place it inside `data/raw/`.

5. Start Jupyter Notebook:

```bash
jupyter notebook
```

6. Run the notebooks sequentially.

## Future Improvements

- Improve model performance and generalization.
- Experiment with advanced imbalance-handling techniques.
- Perform hyperparameter tuning.
- Integrate scientific research data using NLP.
- Combine ML predictions with NLP-based research insights.
- Develop an interactive exoplanet prediction interface.

## Author

**Adhi Agrawal**

---

*Exploring potentially habitable worlds through Machine Learning and Natural Language Processing.*
:::
