# Twitter Sentiment Analysis

A Python project for sentiment analysis of Twitter data. It uses Natural Language Processing (NLP) techniques to classify tweets as positive, negative, or neutral.

## Dataset

The project uses the `Twitter Sentiments.csv` dataset.

## Features

*   **Data Cleaning and Preprocessing:** Removes twitter handles, special characters, numbers, and punctuations.
*   **Exploratory Data Analysis:** Visualizes frequent words using word clouds and analyzes hashtag frequencies.
*   **Sentiment Analysis Model:** Trains a Logistic Regression model to classify tweets.
*   **Model Evaluation:** Evaluates the model using F1 score and accuracy.

## How to Run

1.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn nltk wordcloud scikit-learn
    ```
2.  Run the `sentiment_analysis.py` script:
    ```bash
    python sentiment_analysis.py
    ```
