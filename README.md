# 📄 Resume Classification System

A machine learning project that automatically classifies resumes into job profiles and extracts relevant skills using NLP techniques.

---

## 🚀 Demo

Upload `.docx` or `.pdf` resumes and get:
- Predicted job profile (React Developer, SQL Developer, Workday, PeopleSoft, etc.)
- Extracted skills from the resume
- Visual distribution chart of resume categories

---

## 🗂️ Project Structure

```
Resume_Classification_project/
│
├── 1. Text Extraction from Resume.ipynb   # Extract text from .doc/.docx/.pdf files
├── 2. EDA Resume Classification.ipynb     # Exploratory Data Analysis
├── 3. Model_Building_Final.ipynb          # Model training & evaluation
│
├── app.py                                 # Streamlit web application
├── ModelRFC.joblib                        # Trained Random Forest model
├── VECTOR.joblib                          # Fitted TF-IDF vectorizer
├── skills.csv                             # Skills reference list
│
└── Datasets/
    ├── Resumes/                           # Categorized resume files
    ├── Org_Resumes/                       # Original raw resumes
    └── Test Resumes/                      # Resumes used for testing
```

---

## 🧠 ML Pipeline

1. Text extraction from `.docx` and `.pdf` files
2. Text preprocessing — lowercasing, removing HTML/URLs/numbers, tokenization, stopword removal, lemmatization
3. TF-IDF vectorization
4. Classification using **Random Forest Classifier**
5. Skill extraction using **spaCy NLP**

---

## 📊 Models Evaluated

| Model | Description |
|---|---|
| Random Forest | Final selected model |
| SVM | Support Vector Machine |
| Logistic Regression | Baseline linear model |
| KNN | K-Nearest Neighbors |
| Naive Bayes | Multinomial NB |
| XGBoost | Gradient boosting |
| Decision Tree | Tree-based classifier |
| AdaBoost | Ensemble boosting |

---

## 🏷️ Resume Categories

- React Developer
- SQL Developer
- Workday
- PeopleSoft (Admin, Finance, FSCM, DBA)

---

## ⚙️ Installation

```bash
pip install -r requirement.txt
```

---

## ▶️ Run the App

```bash
streamlit run app.py
```

---

## 🛠️ Tech Stack

- Python
- Streamlit
- scikit-learn
- spaCy
- NLTK
- XGBoost
- pandas, numpy, matplotlib, seaborn
- pdfplumber, docx2txt
