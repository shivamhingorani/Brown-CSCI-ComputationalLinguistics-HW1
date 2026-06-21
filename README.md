# Assignment 1: Bag-of-Words Text Classifier
**Course:** CSCI 1460: Computational Linguistics  
**Institution:** Brown University  
**Term:** Spring 2026

Sentiment classification of tweets using a bag-of-words model. Covers the full NLP ML workflow — data loading, preprocessing, featurization, training, and evaluation — progressing from basic whitespace tokenization through advanced spaCy preprocessing and n-gram featurization.

---

## Parts

| Part | Description | Key Technique |
|------|-------------|---------------|
| 1 | BOW workflow | Binary unigram BOW, `LogisticRegression`, stratified k-fold cross-validation |
| 2 | Improved preprocessing | spaCy lemmatization, stop word / punctuation removal, OOV replacement, top-K vocabulary |
| 3 | Improved featurization | N-gram features (unigrams through 5-grams) |

---

## Dataset

**Tweets_5K.csv** — 5,000 tweets labeled for sentiment (positive / neutral / negative). The same dataset is revisited in Assignment 5 using BERT fine-tuning.

---

## Repository Structure

```
(1) BOW Text Classifier/
└── src/
    ├── Stencil.ipynb
    ├── Tweets_5K.csv
    └── parsed_5000_tweets.spacy    ← cached spaCy-parsed tweets
```
