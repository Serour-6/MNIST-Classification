# 📘 Classification with Scikit-Learn — MNIST Digit Recognition

## 🚀 Project Overview

This project focuses on building and evaluating classifiers for the MNIST handwritten digit dataset. I implemented multiple machine learning techniques—starting from simple binary classifiers all the way to multiclass models—while exploring real-world evaluation strategies and error analysis.

This repository demonstrates my growing skills in:

- Building binary and multiclass classifiers
- Implementing one-vs-rest (OvR) and one-vs-one (OvO) strategies
- Using `SGDClassifier`, `SVM (SVC)`, and `RandomForestClassifier`
- Working with decision scores, thresholds, and probability outputs
- Performing precision/recall analysis, ROC curves, and AUC scores
- Investigating model behavior using confusion matrices
- Conducting error analysis to guide improvements
- Applying feature scaling and understanding its impact
- Gaining intuition on why models make mistakes
- Developing the mindset of an ML practitioner who continuously experiments and iterates

**This isn't just code — it's a deliberate practice of real ML thinking.**

---

## 🧠 What I Learned

### ✅ Binary Classification Pipeline
- Created a 5-detector using `SGDClassifier`
- Calculated accuracy using `cross_val_score`
- Learned why accuracy is often misleading on imbalanced datasets

### 🎯 Precision, Recall & Thresholds
- Retrieved decision scores with `decision_function`
- Explored the precision/recall trade-off
- Plotted precision vs recall curves
- Selected optimal thresholds based on desired precision (e.g., 90%)

### 📈 ROC Curves
- Computed FPR, TPR, and thresholds using `roc_curve`
- Understood when to use ROC curves vs PR curves
- Calculated ROC AUC scores

### 🌲 Comparing Classifiers
- Integrated `RandomForestClassifier`
- Used predicted probabilities for PR/ROC curve comparison
- Observed dramatic improvements over linear models

### 🔟 Multiclass Classification
- Implemented multiclass classification using `SVC` (OvO)
- Used OvR with `SGDClassifier`
- Inspected 10-dimensional decision scores
- Improved accuracy with `StandardScaler`

### 🧩 Confusion Matrices & Error Analysis
- Visualized raw and normalized confusion matrices
- Highlighted only misclassified examples
- Identified which digits are commonly confused (e.g., 5 ↔ 8, 3 ↔ 5)
- Explored reasons why linear models struggle
- Learned how data augmentation can reduce confusion errors

---

## 🔍 Key Visualizations Included

- ✔ Confusion matrices (raw, normalized, errors-only)
- ✔ Precision-Recall curve
- ✔ ROC curve
- ✔ Threshold-based decision visualization
- ✔ Sample images of misclassified digits
- ✔ PR curve comparison (SGD vs Random Forest)

**These plots are extremely valuable when communicating model performance.**

---

## 🛠️ Technologies & Libraries

- **Python 3**
- **Scikit-Learn**
- **Matplotlib**
- **NumPy**
- **(Optional)** Jupyter Notebook

---


## 🔥 Why This Project Matters

This chapter taught me far more than "just train a model."

It made me think like an ML engineer:

- **Evaluate beyond accuracy**
- **Diagnose model weaknesses**
- **Visualize & interpret decisions**
- **Understand trade-offs**
- **Compare multiple models**
- **Perform structured error analysis**
- **Iterate intelligently**

This is the type of thinking required in real ML pipelines.

And the more I build, the more curious I get.  
The more I experiment, the more excited I become.

**I'm nowhere near done — I'm learning more and more and more and more...**

This project is just one step in an endless journey of mastering machine learning.

---

## 🎉 Future Improvements

- Implement convolutional neural networks (CNNs)
- Add full data augmentation pipeline
- Use Keras/TensorFlow to compare deep learning models
- Experiment with PCA + dimensionality reduction
- Build a small Streamlit app to demo digit recognition

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues).

---

## ⭐ Show Your Support

If you found this project helpful, please consider giving it a star!

---
