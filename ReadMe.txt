IMDB Review Sentiment Classification
Project Overview

This project is focused on sentiment analysis of IMDB movie reviews. Given a dataset of reviews and their corresponding sentiments (positive or negative), the goal is to train machine learning models to predict the sentiment of a review.

The project demonstrates the use of two classification models and compares their performance using multiple metrics and visualizations.

Dataset

File: b248ba2b-f19f-4d3c-bde2-0c8ccdcb9485.csv

Description: The dataset contains movie reviews with associated sentiment labels (positive or negative).

Columns:

review: Text of the IMDB review.

sentiment: Target label indicating the sentiment of the review.

Models Used

Logistic Regression

Support Vector Machine (SVM) / Random Forest (depending on your notebook, adjust accordingly)

Both models are trained to classify text reviews into positive or negative sentiments.

Preprocessing Steps

Text cleaning (removing HTML tags, punctuation, and special characters).

Tokenization and vectorization using TF-IDF Transformer.

Train-test split to evaluate model performance.

Metrics and Evaluation

The project evaluates models using:

Accuracy

Precision

Recall

F1-score

Additionally, visualization plots include:

Confusion Matrix

Training/Test performance plots

Instructions to Run the Project

Clone/download the project folder.

Ensure Python 3.x is installed with the following libraries:

pip install pandas numpy scikit-learn matplotlib seaborn


Open the notebook files:

688c7875-0d33-405d-9fd7-a5bae22c29cc.ipynb

a1a905be-6895-4719-b9c6-218df4779504.ipynb

Run the cells sequentially to:

Load the dataset

Preprocess the text data

Train the models

Evaluate and visualize results

Output

Trained models with accuracy and other performance metrics.

Confusion matrix plots for each model.

Comparative analysis of the two classification models.

README references for methodology and results interpretation.

References

Scikit-learn Documentation: https://scikit-learn.org/stable/

TF-IDF Vectorization Guide: https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction

IMDB Reviews Dataset: https://ai.stanford.edu/~amaas/data/sentiment/

Author

Monish D. – Second-year B.Tech CSE (Data Science) student