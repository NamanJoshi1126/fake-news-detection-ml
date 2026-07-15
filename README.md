# Fake News Detection using Machine Learning and NLP

This project classifies news text as **Fake** or **Real** using Natural Language Processing and machine-learning techniques.

## Project Overview

The notebook performs:

- Dataset loading and basic exploratory analysis
- Text cleaning and preprocessing
- TF-IDF vectorization
- Logistic Regression and Random Forest model training
- Model evaluation using classification reports, ROC-AUC, and confusion matrices
- Custom news-text prediction with confidence score

## Dataset

This project uses the ISOT Fake and Real News Dataset from Kaggle:

https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset

The dataset contains `Fake.csv` and `True.csv` files. They are not included in this repository because of their size.

## Results

Both trained models achieved approximately 99% accuracy on the test dataset.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## How to Run

1. Open the notebook in Google Colab.
2. Upload `Fake.csv` and `True.csv`.
3. Run the notebook cells from top to bottom.

## Note

This model detects patterns learned from its training data. Its prediction is not a substitute for professional fact-checking.
## Acknowledgement

This project was adapted and extended from a public Fake News Detection reference implementation, with additional EDA, evaluation visualizations, interactive prediction, and documentation.
