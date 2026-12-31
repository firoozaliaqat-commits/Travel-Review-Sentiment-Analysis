# Travel-Review-Sentiment-Analysis

## Project Overview

This project focuses on analyzing customer feedback from hotel reviews using Natural Language Processing (NLP) and Machine Learning.
The objective is to classify written hotel reviews into three sentiment categories:
- Positive
- Negative
- Neutral
The project uses Python, TF-IDF feature extraction, and Logistic Regression to train a sentiment classification model.

## Objectives

- Analyze customer reviews and understand their sentiment.
- Clean and preprocess textual data.
- Convert text into numerical features using TF-IDF.
- Train a machine learning classification model.
- Evaluate model performance using standard evaluation metrics.
- Predict sentiment for new customer reviews.

## Dataset
**Dataset:** TripAdvisor Hotel Reviews

The dataset contains:
- Review: Written hotel feedback.
- Rating: Customer rating from 1 to 5.

Ratings are converted into sentiment labels:

| Rating | Sentiment |
|---     |---        |
| 1–2    | Negative  |
| 3      | Neutral   |
| 4–5    | Positive  |

*Note: These are rating-derived labels and may not always perfectly represent the sentiment expressed in the review text.*

Dataset source: (https://www.kaggle.com/datasets/andrewmvd/trip-advisor-hotel-reviews)

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF
- Logistic Regression

## Methodology

1. Import required Python libraries.
2. Load and explore the dataset.
3. Analyze rating distribution and missing values.
4. Convert ratings into sentiment labels.
5. Clean and preprocess review text.
6. Split data into training and testing sets.
7. Extract text features using TF-IDF.
8. Train a Logistic Regression classifier.
9. Evaluate the model using accuracy, precision, recall, F1-score, and a confusion matrix.
10. Test predictions on new reviews.

## Model Evaluation

The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

**Actual evaluation results will be added after model training.**

## Limitations
- Sentiment labels are inferred from customer ratings.
- The dataset may contain more positive reviews than negative or neutral reviews.
- Model predictions may not always capture sarcasm, context, or complex opinions.

## Future Improvements
- Compare multiple machine learning algorithms.
- Improve performance on underrepresented sentiment classes.
- Experiment with advanced NLP and deep learning models.
- Develop an interactive sentiment prediction application.

---

**Project:** Travel Review Sentiment Analysis  
**Task:** Machine Learning / NLP Internship Project
