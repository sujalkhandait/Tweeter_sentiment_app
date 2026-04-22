# Twitter Sentiment Analysis

This project performs **sentiment analysis on Twitter data** using **Machine Learning**.  
A dataset of **1.6 million tweets** was preprocessed and used to train a **Logistic Regression model** for classifying sentiments as **positive** or **negative**.

## Features
- Preprocessed **1.6 million tweets**
- Removed noise such as:
  - URLs
  - Mentions (@user)
  - Hashtags
  - Punctuation
  - Stopwords
- Applied text cleaning and tokenization
- Converted text into numerical features using **TF-IDF / Count Vectorization**
- Trained a **Logistic Regression** classifier
- Predicts sentiment of new tweets

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK

## Model
The model was trained using **Logistic Regression**, which provides fast and efficient performance for large-scale text classification tasks.

## Dataset
Twitter sentiment dataset containing **1.6 million tweets**.

## Output
The model classifies tweets into:
- **Positive Sentiment**
- **Negative Sentiment**

## Usage
Run the notebook or script to train the model and test predictions on custom tweets.
