# Duplicate Question Detector using Machine Learning

## About

This project predicts whether two questions have the same meaning using Machine Learning and Sentence Transformers.

The idea behind the project is to combine traditional text-based features with semantic embeddings so that the model can understand both the wording and the meaning of a pair of questions.

The project is built using the Quora Question Pairs dataset.

---

## Features

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Handcrafted text feature engineering
- Sentence embeddings using Sentence Transformers
- Random Forest model
- XGBoost model
- Prediction function for testing custom question pairs

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Sentence Transformers
- XGBoost
- PyTorch
- Jupyter Notebook

---

## Dataset

The project uses the **Quora Question Pairs** dataset.

Each record contains:

- Question 1
- Question 2
- Label indicating whether the questions are duplicates

---

## Project Workflow

1. Load the dataset
2. Clean missing values
3. Perform exploratory data analysis
4. Create text-based features such as:
   - Question length
   - Number of words
   - Common words
   - Word sharing ratio
5. Generate sentence embeddings using the MiniLM model
6. Combine handcrafted features with embeddings
7. Train Machine Learning models
8. Evaluate model performance
9. Predict whether new question pairs are duplicates

---

## Example

Question 1

```
How do I learn Python?
```

Question 2

```
What is the best way to learn Python?
```

Prediction

```
Duplicate ✅
```

---

## Repository Structure

```
Duplicate_Question_Detector
│
├── Duplicate_Question_Detector.ipynb
└── README.md
```

---

## Future Improvements

- Build a web interface using Streamlit or Flask
- Save the trained model for deployment
- Experiment with transformer-based classifiers
- Improve prediction speed for large datasets
