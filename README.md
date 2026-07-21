# Sentiment Analysis using Machine Learning

## 📌 Project Overview

This project performs **Sentiment Analysis** on movie reviews from the IMDb dataset. The objective is to classify reviews as **Positive** or **Negative** using Natural Language Processing (NLP) techniques and Machine Learning.

The project includes data preprocessing, feature extraction using TF-IDF, model training, and evaluation.

---

## 🚀 Features

* Data preprocessing and cleaning
* HTML tag removal
* URL removal
* Punctuation removal
* Stopword removal
* Text stemming using Porter Stemmer
* TF-IDF Vectorization
* Sentiment classification using Machine Learning
* Model performance evaluation

---

## 📂 Dataset

* **Dataset:** IMDb Movie Reviews Dataset
* Total Reviews: **50,000**
* Classes:

  * Positive
  * Negative

> **Note:** The dataset is not included in this repository because of its size. You can download the IMDb Movie Reviews Dataset from Kaggle or another public source and place it in the project directory.

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* NLTK
* Scikit-learn
* Matplotlib
* Seaborn

---

## 📋 Project Workflow

1. Load the IMDb dataset
2. Convert text to lowercase
3. Remove HTML tags
4. Remove URLs
5. Remove punctuation
6. Remove stopwords
7. Perform stemming
8. Encode sentiment labels
9. Convert text into numerical features using TF-IDF
10. Split data into training and testing sets
11. Train the Machine Learning model
12. Evaluate model performance

---

## 📊 Machine Learning Pipeline

```text
IMDb Reviews
      │
      ▼
Text Preprocessing
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Train-Test Split
      │
      ▼
Machine Learning Model
      │
      ▼
Prediction
      │
      ▼
Evaluation
```

---

## 📁 Repository Structure

```text
Sentiment_Analysis/
│
├── SentimantAnalysis.ipynb
├── README.md
└── IMDB Dataset.csv (download separately)
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/Srihitha234/Sentiment_Analysis.git
```

Move into the project folder:

```bash
cd Sentiment_Analysis
```

Install the required libraries:

```bash
pip install pandas numpy nltk scikit-learn matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
SentimantAnalysis.ipynb
```

---

## 📈 Results

The model predicts whether a movie review expresses **positive** or **negative** sentiment after preprocessing and TF-IDF feature extraction. Model performance is evaluated using standard classification metrics such as accuracy and a classification report.

---

## 📌 Future Improvements

* Compare multiple Machine Learning algorithms
* Hyperparameter tuning
* Deep Learning models (LSTM, GRU)
* Transformer-based models (BERT)
* Deploy the model as a web application using Streamlit or Flask

---

## 👩‍💻 Author

**Srihitha**

GitHub: https://github.com/Srihitha234
