# 📧 Email Spam Detector with Machine Learning

This project provides a Python script (`spam.py`) that uses machine learning to classify SMS messages as "spam" or "ham" (not spam). The model is based on feature extraction (TF-IDF), natural language processing techniques, and logistic regression to achieve reliable results on the classic SMS spam dataset (`spam.csv`).

---

## 🗂️ Files

- **spam.py** — The main Python script that:
  - Loads and preprocesses the data
  - Trains a spam classification model
  - Reports model accuracy and metrics
  - Allows for prediction of single custom messages (demo)

- **spam.csv** — The labeled SMS dataset:
  - Two columns: `v1` (label: "ham" or "spam") and `v2` (message text)
  - Used for training/testing the model

---

## 🛠 Dependencies

- Python 3.x
- pandas
- numpy
- scikit-learn (`sklearn`)
- nltk

Install requirements: `pip install pandas numpy scikit-learn nltk`
The script will automatically download required NLTK data on first run.

---

## 🚀 Usage

1. Ensure both `spam.py` and `spam.csv` are in the same directory.
2. Run the script: `python spam.py`
3. The script will:
- Load and preprocess the dataset
- Train/test a logistic regression classifier (with an 80/20 data split)
- Print accuracy and a classification report
- Predict on a sample message (you can easily extend this to predict your own)

---

## 🧑‍💻 How It Works

- **Data Preprocessing:**
- Lowercases, removes special characters
- Removes English stopwords
- Applies stemming (reduces words to base form)
- **Vectorization:** Converts text to TF-IDF feature vectors (max 3000 features)
- **Model:** Logistic Regression classifier from scikit-learn
- **Evaluation:** Prints out overall accuracy and a per-class breakdown

---

## 📄 Example Row from spam.csv

| v1   | v2                                                                             |
|------|--------------------------------------------------------------------------------|
| ham  | "Sorry, I now then c ur msg. Yar lor so poor thing... But only 4 one night..."  |
| spam | "Urgent! call 09066350750 from your landline. Your complimentary 4 Ibiza Holiday or 10,000 cash await collection." |

---

## 💡 Extending

- You can modify the script to predict on live input or through a GUI.
- Experiment with different classifiers or preprocess steps for improved accuracy.

---

## 📜 License

MIT License — free for learning, teaching, and commercial use.

--- 

**This project is perfect for hands-on NLP, ML, and Python experience with real-world email data.**
