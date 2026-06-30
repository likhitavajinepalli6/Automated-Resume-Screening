# Automated Resume Screening

An AI-powered Resume Screening System that automates the initial candidate shortlisting process using Natural Language Processing (NLP) and Machine Learning.

The application analyzes uploaded resumes, extracts meaningful information, compares candidate skills with job requirements, and predicts the most suitable category while providing a fit score and candidate ranking.

---

## Features

- Upload one or multiple resumes (PDF)
- Extract text from resumes automatically
- Perform NLP-based text preprocessing
- TF-IDF vectorization for feature extraction
- Resume classification using Logistic Regression
- Match candidate skills with job description
- Calculate fit score and confidence score
- Detect candidate skills, experience, and projects
- Rank resumes based on suitability
- Simple and responsive Flask web interface

---

## Tech Stack

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Python
- Flask

**Machine Learning & NLP**
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- NLTK

**Libraries**
- Pandas
- NumPy
- PyPDF2
- Pickle

---

## Project Structure

```
Automated-Resume-Screening/
│
├── app.py
├── resume.ipynb
├── resume_classifier_model.pkl
├── tfidf_vectorizer.pkl
├── requirements.txt
├── README.md
├── .gitignore
│
└── templates/
    └── index.html
```

---

## Workflow

1. Upload one or more resumes.
2. Enter the job description.
3. Extract text from uploaded PDF resumes.
4. Preprocess the text using NLP techniques.
5. Convert text into TF-IDF feature vectors.
6. Predict the candidate category using a trained Logistic Regression model.
7. Calculate fit score based on skills, experience, and projects.
8. Rank candidates according to their suitability.

---

## Installation

Clone the repository

```bash
git clone https://github.com/likhitavajinepalli6/Automated-Resume-Screening.git
```

Move into the project folder

```bash
cd Automated-Resume-Screening
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Open your browser and visit

```
http://127.0.0.1:5000
```

---

## Machine Learning Pipeline

- Resume Text Extraction
- Text Cleaning
- Tokenization
- Stopword Removal
- TF-IDF Feature Extraction
- Logistic Regression Classification
- Resume Ranking

---


