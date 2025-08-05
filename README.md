# 📩 Email/SMS Spam Classifier using Machine Learning

This is a simple and effective **Email/SMS Spam Classifier** built using **Python**, **Streamlit**, **NLTK**, **TF-IDF vectorizer**, and a **Multinomial Naive Bayes (MNB)** model. The project provides a web-based interface where users can input any message and instantly get a prediction whether the message is **Spam** or **Not Spam**.

The model is trained on a dataset of labeled SMS messages and includes full text preprocessing using Natural Language Processing (NLP) techniques. This is a complete end-to-end machine learning application that can be used as a starting point for more advanced spam detection systems.

---

## 📌 What This Project Does

- Accepts an input message (email or SMS)
- Preprocesses the message using:
  - Lowercasing
  - Tokenization
  - Removing punctuation and stopwords
  - Stemming
- Converts the cleaned message into a numerical format using TF-IDF
- Classifies the message using a trained Multinomial Naive Bayes (MNB) model
- Shows the result as either **"Spam"** or **"Not Spam"**

---

## 🛠️ Python Libraries Used

Here is a breakdown of the imports used in the project and why they are needed:

- `import streamlit as st`  
  ➤ Used to build the web interface for the app. Streamlit allows creating interactive UI components like text input areas and buttons.

- `import pickle`  
  ➤ Used for loading the pre-trained model (`model.pkl`) and the TF-IDF vectorizer (`vectorizer.pkl`) from disk.

- `import string`  
  ➤ Helps in removing punctuation marks during text preprocessing.

- `from nltk.corpus import stopwords`  
  ➤ Provides a list of common English stopwords (like "the", "is", "and", etc.) that are removed to focus on meaningful words.

- `import nltk`  
  ➤ Base NLTK module, used for downloading tokenizers and stopwords.

- `from nltk.stem.porter import PorterStemmer`  
  ➤ Used for stemming words to their root form (e.g., “running” → “run”) to reduce vocabulary size.

---

## 🧠 How It Works

### Text Preprocessing

The function `transform_text()` does the following steps:

1. Converts text to lowercase  
2. Tokenizes the text (splits it into individual words)  
3. Removes non-alphanumeric tokens  
4. Removes English stopwords and punctuation  
5. Applies stemming using the Porter Stemmer  
6. Joins the processed tokens back into a string

---

## 🚀 Demo

![App Screenshot](Screenshot.png)  
