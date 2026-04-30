# Student Segmentation & Risk Detection using K-Means

## Problem Statement
Educational institutions often lack data-driven methods to identify at-risk students early. This project aims to segment students based on behavioral and academic patterns to proactively detect risk groups.

---

## Solution Overview
Developed an unsupervised machine learning pipeline using K-Means clustering to group students into meaningful segments such as:
- High Performers
- Average Students
- At-Risk Students

The system enables early intervention strategies based on cluster insights.

---

## Key Features
- Data preprocessing and normalization
- Feature engineering for student behavior metrics
- K-Means clustering for segmentation
- Cluster interpretation and labeling
- Risk group identification

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn

---

## Architecture / Pipeline
Raw Data → Cleaning → Feature Engineering → Normalization → K-Means Clustering → Cluster Analysis → Risk Labeling

---

## Results & Insights
- Successfully segmented students into distinct behavioral clusters
- Identified at-risk group based on low engagement and performance metrics
- Improved interpretability of student performance patterns

---
## Future Improvements
Integrate real-time data pipeline
Deploy model as API
Add dashboard for visualization

--- 

## How to Run
```bash
git clone https://github.com/Lucky4766/student-risk-segmentation-kmeans.git
cd student-risk-segmentation-kmeans
pip install -r requirements.txt
python main.py

---
