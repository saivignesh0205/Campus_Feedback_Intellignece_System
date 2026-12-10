# 🎓 AI-Powered Campus Feedback Intelligence System

An Artificial Intelligence and Data Science project that analyzes student feedback using Natural Language Processing (NLP) and Machine Learning (ML) to understand student opinions, identify campus-related issues, and generate actionable insights for campus improvement.

## 📌 Project Overview

Educational institutions receive feedback from students regarding various campus facilities and academic services. Manually analyzing large amounts of feedback can be time-consuming and difficult.

The **AI-Powered Campus Feedback Intelligence System** aims to automate this process by applying NLP and Machine Learning techniques to student feedback.

The system analyzes feedback, predicts sentiment, classifies feedback into relevant categories, and generates insights that can help institutions identify areas requiring improvement.

## 🎯 Project Objectives

- Analyze student feedback using Natural Language Processing.
- Perform text cleaning and preprocessing.
- Classify feedback into Positive, Negative, and Neutral sentiments.
- Identify the category associated with each feedback.
- Compare different Machine Learning algorithms.
- Identify frequently reported campus issues.
- Generate visualizations and actionable improvement suggestions.

## 📂 Dataset Description

The project uses a campus feedback dataset containing student opinions about academic and non-academic services.

**Original dataset details:**
- Total rows: 280
- Total columns: 14
- Feedback categories: 12
- Missing values identified: 60
- Exact duplicate rows: 0

### Feedback Categories

1. Teaching
2. Course Content
3. Examination
4. Lab Work
5. Library Facilities
6. Extracurricular Activities
7. Wi-Fi
8. Classroom
9. Transportation
10. Canteen
11. Cleanliness
12. Other Services

The dataset was cleaned and processed before being used for NLP and Machine Learning tasks.

## ⚙️ Project Workflow

The project was completed through the following stages:

### 1. Exploratory Data Analysis (EDA)
- Dataset inspection
- Missing-value analysis
- Duplicate-record checking
- Data distribution analysis
- Data visualization

### 2. Data Preprocessing
- Handling missing values
- Cleaning feedback text
- Preparing the dataset for NLP processing

### 3. Natural Language Processing (NLP)
- Tokenization
- Stopword removal
- Text cleaning
- Lemmatization
- Bag of Words (BoW)
- Term Frequency–Inverse Document Frequency (TF-IDF)

### 4. Sentiment Analysis

Student feedback is classified into three sentiment categories:

- Positive
- Negative
- Neutral

### 5. Feedback Category Classification

Machine Learning models are trained to predict the relevant campus feedback category.

### 6. Machine Learning Model Comparison

Five algorithms were implemented and evaluated:

- Support Vector Machine (SVM)
- Logistic Regression
- Random Forest
- Naive Bayes
- XGBoost

Performance was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 7. Model Integration

The trained models were integrated to generate predictions from new feedback.

The integrated system performs:
- Sentiment prediction
- Feedback category prediction

### 8. Insight Generation

The final stage focuses on extracting useful information from the analyzed feedback.

Outputs include:
- Campus feedback insights
- Frequently reported issues
- Campus improvement suggestions
- Visualizations and analytical summaries

## 📊 Machine Learning Results

### Sentiment Analysis Performance

| Algorithm | Accuracy | F1-score |
|---|---:|---:|
| SVM | 85.74% | 84.37% |
| Random Forest | 85.32% | 84.34% |
| Logistic Regression | 84.28% | 83.89% |
| Naive Bayes | 83.02% | 82.61% |
| XGBoost | 80.08% | 79.32% |

**Best-performing model by accuracy: SVM**

### Feedback Category Classification

| Algorithm | Accuracy | F1-score |
|---|---:|---:|
| SVM | 86.58% | 86.56% |
| Logistic Regression | 86.58% | 86.70% |
| Random Forest | 86.79% | 86.93% |
| Naive Bayes | 86.79% | 86.80% |
| XGBoost | 85.12% | 85.34% |

**Best-performing model by F1-score: Random Forest**

*Note: Results are based on the model evaluation outputs obtained during the project.*

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| NLTK | NLP preprocessing |
| Scikit-learn | Machine Learning |
| XGBoost | Machine Learning algorithm |
| TF-IDF | Text feature extraction |

## 📁 Project Outputs

The project generated the following types of output files:

- Cleaned campus feedback dataset
- NLP-processed dataset
- Bag of Words feature dataset
- TF-IDF feature dataset
- Training and testing datasets
- Sentiment analysis model results
- Feedback category classification results
- Confusion matrices
- Campus feedback insight report
- Frequently reported issues
- Campus improvement suggestions

## 👥 Project Team

**Artificial Intelligence & Data Science Internship**

Wyntrix Innovations (OPC) Private Limited

| Team Member | Role |
|---|---|
| Saivignesh B | Team Lead |
| Hariharan I | Team Member |
| Mirudhulan P | Team Member |
| Lakshman Nikkam T | Team Member |
| Varun Raam N | Team Member |

The project was developed collaboratively, with team members implementing and evaluating different Machine Learning algorithms.

## 🚀 Future Enhancements

- Develop a user-friendly web application.
- Integrate real-time student feedback collection.
- Improve prediction accuracy with larger datasets.
- Introduce priority detection for critical campus issues.
- Provide interactive dashboards for administrators.
- Generate automated recommendations for campus improvement.

## 🎓 Learning Outcomes

Through this project, the team gained practical experience in:

- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Natural Language Processing
- Feature Extraction
- Machine Learning Model Development
- Model Evaluation and Comparison
- Model Integration
- Data Visualization
- Insight Generation
- Collaborative Project Development

## 📌 Conclusion

The AI-Powered Campus Feedback Intelligence System demonstrates how Artificial Intelligence, Natural Language Processing, and Machine Learning can be applied to analyze student feedback.

By identifying sentiment, classifying feedback categories, and generating meaningful insights, the project provides a foundation for data-driven campus improvement.

---

**Project Domain:** Artificial Intelligence & Data Science  
**Project Type:** Internship Team Project  
**Development Environment:** Google Colab  
**Programming Language:** Python
