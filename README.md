# XSS Detection Using Convolutional Neural Networks

This repository contains the implementation and experiments from our research paper **"An Efficient Convolutional Neural Network for Automated Detection of XSS Attacks"**. The project applies deep learning techniques to detect **Cross-Site Scripting (XSS)** attacks in web applications.

## 📌 Project Overview

Cross-Site Scripting (XSS) is one of the most prevalent security vulnerabilities in modern web applications. Attackers inject malicious code into websites, compromising sensitive data and user accounts.

In this project:

* Input sentences containing HTML/JavaScript code snippets are converted into **ASCII-encoded grayscale images (100×100)**.
* A **Convolutional Neural Network (CNN)** learns spatial patterns associated with benign vs. malicious content.
* The trained model achieves **99% training accuracy** and **99.34% validation accuracy** on the dataset.
* The model is further tested on real-world websites (e.g., OWASP Juice Shop) to demonstrate practical applicability.

---

## 📊 Dataset

* Source: [Kaggle XSS Dataset](https://www.kaggle.com/) (contains labeled benign and XSS attack samples).
* Composition: Sentences/snippets from web applications labeled as:

  * **0 → Benign**
  * **1 → XSS Attack**
* Preprocessing steps:

  * ASCII encoding of text sequences
  * Conversion into grayscale images
  * Normalization and resizing

---

## 🏗️ Model Architecture

* **Convolutional Layers** (64, 128, 256 filters, ReLU activation)
* **Max Pooling Layers** (2×2)
* **Fully Connected Layers** (256, 128, 64 neurons, ReLU)
* **Output Layer**: 1 neuron (Sigmoid activation for binary classification)
* **Optimizer**: Adam
* **Loss Function**: Binary Cross-Entropy

---

## ⚙️ Requirements

Install dependencies before running the notebook:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow keras opencv-python requests pyyaml
```

---

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/TanazzahRehman/xss_detection.git
   cd xss_detection
   ```

2. Open and run the Jupyter Notebook:

   ```bash
   jupyter notebook XSS_Detection_by_machine_learning.ipynb
   ```

3. Training & Evaluation:

   * The dataset is automatically preprocessed into grayscale images.
   * Train/test split: **80/20**
   * Trained for **40 epochs** with **batch size 128**.

4. Real Website Testing:

   * The notebook includes a demo where HTML content from a live website is analyzed.
   * Insecure lines are flagged if malicious scripts are detected.

---

## 📈 Results

* **Training Accuracy:** 99.7%
* **Validation Accuracy:** 99.34%
* **Confusion Matrix, ROC, and AUC (0.99)** show strong performance.
* Successfully detected injected XSS payloads in OWASP test websites.

---

## 🚀 Applications

* Web application security testing tools
* Browser extensions to block malicious inputs
* IoT/robotic systems with web-based dashboards



---
