# Email-Spam-Detection-NLP
NLP-based SMS spam detection using text preprocessing, TF-IDF, Multinomial Naive Bayes, and Logistic Regression.


# Email Spam Detection using NLP

## Project Overview
This project develops a Natural Language Processing (NLP)
classification model to distinguish spam messages from
legitimate messages (ham).

The project uses the SMS Spam Collection dataset and
machine learning techniques with TF-IDF feature extraction.

## Dataset
- Dataset: SMS Spam Collection
- Source: UCI Machine Learning Repository
- Original records: 5,574 messages
- Classes: Ham and Spam

## Methodology
1. Data loading and exploration
2. Class distribution analysis
3. Text preprocessing:
   - Lowercase conversion
   - Punctuation removal
   - Stopword removal
4. TF-IDF feature extraction
5. Train-test split (80:20)
6. Model training:
   - Multinomial Naive Bayes
   - Logistic Regression
7. Model evaluation
8. New message prediction
9. WordCloud visualization

## Model Performance

| Metric | Logistic Regression | Multinomial Naive Bayes |
|---|---:|---:|
| Accuracy | 96.86% | 96.68% |
| Precision | 100.00% | 100.00% |
| Recall | 76.51% | 75.17% |
| F1-score | 86.69% | 85.82% |

Logistic Regression achieved the best F1-score
among the two evaluated models.

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF
- Google Colab

## Notebook
03_Email_Spam_Detection.ipynb

## How to Run
1. Open the notebook using Google Colab.
2. Run the cells sequentially.
3. Download the SMS Spam Collection dataset
   from the UCI repository if needed.

## Notes
The dataset contains SMS messages rather than raw emails.
The model uses TF-IDF features generated from cleaned text.

## Author
Ilhamdi Taufik
