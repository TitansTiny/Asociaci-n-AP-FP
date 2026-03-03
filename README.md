# 🛒 Market Basket Analysis

### Association Rules with Apriori & FP-Growth

## 🚀 Overview

This project implements a complete Market Basket Analysis workflow using association rule mining techniques to discover hidden purchasing patterns within transactional data.

Two classical algorithms were implemented and compared:

* **Apriori**
* **FP-Growth**

The objective was to identify frequent itemsets and generate meaningful association rules that can support decision-making processes such as recommendation systems, product bundling, and sales optimization strategies.

This project demonstrates applied knowledge in:

* Frequent pattern mining
* Association rule learning
* Pattern evaluation metrics
* Algorithm comparison
* Data transformation for transactional modeling

---

# 🎯 Problem Statement

Retail and transactional datasets often contain implicit relationships between items that are not immediately visible.

The goal of this project was to:

* Transform raw transactional data into suitable format
* Extract frequent itemsets
* Generate high-confidence association rules
* Compare Apriori and FP-Growth in performance and output quality
* Interpret business implications of discovered rules

---

# 🛠 Tech Stack

* **Python**
* **Pandas**
* **NumPy**
* **Mlxtend**
* **Matplotlib / Seaborn**

---

# 🧠 Project Workflow

## 1️⃣ Data Preparation

* Loading transactional dataset
* Cleaning missing or invalid entries
* Transforming transactions into one-hot encoded format
* Creating basket representation matrix

This transformation is essential for frequent itemset mining algorithms.

---

## 2️⃣ Frequent Itemset Mining

### 🔹 Apriori Algorithm

* Iterative candidate generation
* Pruning based on minimum support
* Controlled combinatorial growth

Advantages:

* Conceptually simple
* Transparent step-by-step generation

Limitations:

* Computationally expensive for large datasets

---

### 🔹 FP-Growth Algorithm

* Construction of FP-Tree
* Pattern extraction without candidate generation
* More computationally efficient

Advantages:

* Faster on large datasets
* Avoids expensive candidate generation

---

## 3️⃣ Association Rule Generation

From frequent itemsets, rules were generated using:

* Minimum support threshold
* Minimum confidence threshold

Rules evaluated using:

* Support
* Confidence
* Lift

Where:

* **Support** → Frequency of itemset
* **Confidence** → Conditional probability
* **Lift** → Strength of association compared to independence

---

## 4️⃣ Rule Evaluation & Comparison

Both algorithms were compared in terms of:

* Number of rules generated
* Computational performance
* Quality of association metrics
* Interpretability of results

FP-Growth demonstrated better scalability, while Apriori provided more transparent iterative logic.

---

# 📊 Results

Key insights:

* Strong associations identified between specific product categories
* Lift values > 1 indicated meaningful relationships
* FP-Growth achieved similar rule quality with better performance efficiency
* Threshold tuning significantly impacts rule relevance

The analysis highlights how rule-based systems can support:

* Recommendation engines
* Cross-selling strategies
* Inventory optimization
* Product bundling

---

# 📈 What This Project Demonstrates

✔ Understanding of frequent pattern mining
✔ Implementation of classical data mining algorithms
✔ Comparative algorithm analysis
✔ Transactional data modeling
✔ Business interpretation of association rules
✔ Performance vs interpretability trade-off evaluation

---

# 🚀 How to Run

Install dependencies:

```bash id="k9xq2m"
pip install pandas numpy mlxtend matplotlib seaborn
```

Run the notebook:

```bash id="pjr8s1"
jupyter notebook Asociación_AP_FP.ipynb
```

---

# 🔍 Key Learnings

* Support and confidence thresholds drastically influence rule quality.
* FP-Growth scales better than Apriori for larger datasets.
* Lift is critical for identifying truly meaningful associations.
* Rule mining is highly applicable in recommendation systems.

---

# 📌 Future Improvements

* Implement constraint-based rule filtering
* Apply to real e-commerce dataset
* Deploy as recommendation microservice
* Integrate with collaborative filtering methods
* Build interactive dashboard for rule exploration
