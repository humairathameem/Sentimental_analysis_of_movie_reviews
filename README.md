# ReviewSense — Sentiment Analysis of Movie Reviews

## Project Overview

ReviewSense is a Natural Language Processing (NLP) project that uses machine learning to classify movie reviews as **positive** or **negative**.

The project uses the **IMDB Dataset of 50K Movie Reviews** and explores how raw text can be transformed into numerical features that machine learning models can understand.

## Objective

The main objective of this project is to build a sentiment classification model that can:

- Analyze movie reviews
- Predict whether a review is positive or negative
- Compare different machine learning approaches
- Identify words that are strongly associated with positive and negative sentiment
- Predict the sentiment of new, unseen reviews

## Dataset

**Dataset:** IMDB Dataset of 50K Movie Reviews

**Source:** Kaggle

The dataset contains:

- 50,000 movie reviews
- 25,000 positive reviews
- 25,000 negative reviews
- 2 main columns:
  - `review` — the movie review text
  - `sentiment` — positive or negative

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK

## Project Progress

### Completed

- [x] Project overview
- [x] Library setup
- [x] Dataset loading
- [x] Dataset understanding
- [x] Exploratory Data Analysis

### In Progress

- [ ] Text preprocessing
- [ ] Bag-of-Words
- [ ] TF-IDF
- [ ] Multinomial Naive Bayes
- [ ] Logistic Regression
- [ ] Model evaluation and comparison
- [ ] Most predictive words
- [ ] Error analysis
- [ ] Custom sentiment prediction function

## Initial Findings

The initial analysis shows that:

- The dataset contains 50,000 reviews.
- The dataset is evenly divided between positive and negative reviews.
- There are no missing values in the main dataset columns.
- Reviews vary considerably in length.
- The raw reviews contain natural-language elements such as punctuation, capitalization, and HTML tags that need to be considered during preprocessing.
