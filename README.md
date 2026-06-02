# Personalized Content-Based Recommendation System on Amazon Fine Food Reviews

### A Comparative Analysis of Sparse Vector Distance Metrics

This repository implements a personalized **Content-Based Filtering Recommendation System** on the Amazon Fine Food Reviews dataset. It features a comparative analysis of three geometric distance/similarity metrics in a sparse, high-dimensional vector space:
1. **Cosine Similarity**
2. **$L_2$-Normalized Euclidean Distance**
3. **Manhattan Distance ($L_1$ Norm)**

---

## 🚀 Key Features

* **Review-Aggregated Product Profiles:** Since the dataset lacks explicit product metadata, custom product profiles are constructed by aggregating all historical reviews written for each product in the training set.
* **Stratified 80/20 Train/Test Split:** Split is computed per user to prevent data leakage and ensure personalized evaluation.
* **Rating-Weighted User Profiles:** User preference profiles are represented as the rating-weighted average of the TF-IDF vectors of products they rated highly ($\text{Score} \ge 4$).
* **Sublinear TF-IDF Vectorization:** Product profiles are mapped to a vector space of **16,086 dimensions** with sublinear term-frequency scaling and document frequency filters.
* **Curse of Dimensionality Analysis:** Rigorous empirical and theoretical validation of the collapse of the $L_1$ metric in sparse, high-dimensional spaces.

---

## 📊 System Architecture

The recommendation engine executes the following sequential pipeline:

![System Architecture](system_architecture.png)

---

## 📈 Performance Comparison & Evaluation

The system was evaluated on the $20\%$ held-out test histories of **1,000 highly active users** across three metrics: **Precision@5**, **Recall**, and **Mean Average Precision (MAP)**.

| Distance Metric | Precision@5 | Recall | MAP |
| :--- | :---: | :---: | :---: |
| **Cosine Similarity** | **45.59%** | **44.35%** | **48.71%** |
| **$L_2$-Normalized Euclidean** | **45.59%** | **44.35%** | **48.71%** |
| **Manhattan Distance ($L_1$)** | **27.45%** | **28.33%** | **29.60%** |

![Performance Comparison](performance_comparison.png)

### Theoretical Implications
* **Cosine-Euclidean Equivalence:** Under normalized vector settings, minimizing Euclidean distance is mathematically equivalent to maximizing Cosine similarity, yielding identical ranking outputs (both achieving $48.71\%$ MAP).
* **Manhattan Degradation:** Due to the Curse of Dimensionality (Beyer et al. Theorem), the Manhattan distance metric collapses in 16,086-dimensional sparse spaces because non-overlapping coordinates result in uniform distance profiles, introducing significant ranking noise.

---

## 🛠️ Setup & Installation

### Prerequisites
* Python 3.8+
* Database files should be placed in `archive/database.sqlite` (or `Reviews.csv`).

### Installation
Clone the repository and install the dependencies:
```bash
git clone https://github.com/Ha-ni12/Amazon-Fine-Food-Recommender-A-Comparative-Study-of-Sparse-Vector-Metrics.git
cd Amazon-Fine-Food-Recommender-A-Comparative-Study-of-Sparse-Vector-Metrics
pip install -r requirements.txt
```

### Running the Recommender
Launch the Jupyter notebook to run the data preprocessing, training, and evaluation pipelines:
```bash
jupyter notebook amazon_fine_food_recommender.ipynb
```

---

## 📄 Academic Report
The full LaTeX project report detailing the mathematical formulation, proof of equivalence, and empirical validation is available in [IEEE_Project_Report.tex](IEEE_Project_Report.tex) or the PDF output [IEEE_Project_Report.pdf](IEEE_Project_Report.pdf).
