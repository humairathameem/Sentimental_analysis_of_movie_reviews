# ReviewSense — Sentiment Analysis of Movie Reviews

## About the Project

ReviewSense is an NLP project that predicts whether a movie review is **positive or negative** using machine learning.

The project uses the **IMDB Dataset of 50K Movie Reviews** and covers the complete process of working with text data, from preprocessing and feature extraction to model training and evaluation.

## Dataset

The dataset contains **50,000 movie reviews**, with:

- 25,000 positive reviews
- 25,000 negative reviews

**Source:** Kaggle — IMDB Dataset of 50K Movie Reviews

## Tools Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- NLTK
- Jupyter Notebook

## Approach

The reviews were cleaned and converted into numerical features using two different approaches:

- **Bag-of-Words + Multinomial Naive Bayes**
- **TF-IDF + Logistic Regression**

The models were then compared using accuracy, precision, recall, and F1-score. The final model was also analyzed using a confusion matrix, predictive words, and error analysis.

## Results

| Model | Features | Accuracy | F1-Score |
|---|---|---:|---:|
| Multinomial Naive Bayes | Bag-of-Words | 85.03% | 84.53% |
| **Logistic Regression** | **TF-IDF** | **89.99%** | **90.04%** |

**Logistic Regression with TF-IDF** was the best-performing model and correctly classified **8,999 out of 10,000 test reviews**.

## Key Takeaway

The project showed that TF-IDF combined with Logistic Regression can perform very well for movie-review sentiment classification. At the same time, the error analysis showed that things like **sarcasm, mixed opinions, negation, and context** can still be challenging for traditional NLP models.

A custom prediction function was also created to classify new movie reviews.

## Project Structure

```text
ReviewSense/
│
├── .venv/
├── Data/
│   └── IMDB Dataset.csv
├── Images/
├── Notebooks/
│   └── ReviewSense_Sentiment_Analysis.ipynb
├── Outputs/
├── Summary/
│   └── sentimental_analysis_summary.pdf
└── README.md