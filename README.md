# 🧠 Dyslexia Detection using Machine Learning

## 📌 Overview

This project is a **Flask-based web application** that predicts dyslexia using machine learning models.
It uses user interaction data (clicks, hits, misses, accuracy, etc.) to classify whether a user shows signs of dyslexia.

The system supports:

* Manual input via web form
* Bulk prediction using Excel/CSV files

---

## ⚙️ Tech Stack

* **Backend:** Python, Flask
* **Machine Learning:** Scikit-learn
* **Data Processing:** Pandas, NumPy
* **Frontend:** HTML, CSS (templates + static)

---

## 🧩 Project Structure

```
PROJ_4/
│── app.py
│── templates/
│── static/
│── .gitignore
│── requirements.txt
│── README.md
```

---

## 🚀 How It Works

### 1. Input Collection

User provides:

* Gender, language info, age
* 32 rounds of interaction metrics:

  * Clicks
  * Hits
  * Misses
  * Score
  * Accuracy
  * Miss rate

---

### 2. Data Processing

* Input is passed through a **preprocessing pipeline**
* Handles scaling and transformations

---

### 3. Prediction

* Processed data is fed into trained ML model
* Output:

  * Dyslexia prediction result

---

## 🔄 Features

### ✔ Manual Input

* Users fill a form → instant prediction

### ✔ File Upload

* Upload `.csv` or `.xlsx`
* System auto-processes and predicts

---

## 🧪 Example Use Cases

### Example 1

A teacher inputs student interaction data manually → gets prediction instantly.

### Example 2

A school uploads CSV of multiple students → bulk evaluation done automatically.

---

## ▶️ Run Locally

### 1. Clone repo

```bash
git clone https://github.com/your-username/repo-name.git
cd repo-name
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run app

```bash
python app.py
```

### 4. Open browser

```
http://127.0.0.1:5000/
```

---

## ⚠️ Important Notes

* Model files (`.pkl`) are not included in this repo
* You must provide trained model + pipeline separately

---

## 🔒 Limitations

* Basic authentication (hardcoded login)
* Model performance depends on training dataset quality
* Not production-ready (development setup)

---

## 📈 Future Improvements

* Replace hardcoded login with secure authentication
* Deploy using Docker + cloud platform
* Improve UI/UX
* Add real-time analytics dashboard

---

## 👨‍💻 Author

Mahesh Babu Devulapally
Backend Developer | ML Enthusiast

---

## 🧠 Keywords

Dyslexia Detection, Machine Learning, Flask, Ensemble Learning, Prediction System
