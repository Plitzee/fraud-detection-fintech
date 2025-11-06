**Project Title** - Detecting Fraud in Financial Transactions Using Machine Learning and Network Analysis



**Overview**



This project explores fraud detection for a financial institution using a hybrid approach that combines machine learning models (Random Forest, XGBoost, SVM, MLP) with link analysis (via NetworkX). The goal was twofold:



Accurately classify fraudulent transactions using behavioral and engineered features.



Reveal hidden patterns and fraud rings by modeling user interactions as a graph.



**Technologies**



Python (Pandas, Scikit-learn, NetworkX, XGBoost)



Jupyter Notebook



LaTeX (for academic report formatting)



Matplotlib / Seaborn (for visualization)



Graph analytics (community detection, centrality measures)



**Key Insights**



Community fraud behavior: Fraudsters tend to form clusters by sharing common devices, IP addresses, or contact details.



Top predictors included:



is\_connected\_to\_fraud (binary graph-based feature)



community\_fraud\_rate (average fraud rate in a user's community)



num\_devices (number of unique devices per user)



Random Forest emerged as the best-performing model, achieving ~95% accuracy, high F1-score, and strong interpretability compared to other models.



Link analysis uncovered previously undetected fraudulent communities, which can aid in early detection and flagging suspicious users.



**Contents**



FraudDetection.ipynb: Main notebook with data cleaning, feature engineering, modeling, evaluation, and graph analysis.



images/: Visuals including feature importance, fraud ring networks, and AUC curves.



report/: Project final report.



requirements.txt: All necessary packages to reproduce the analysis.



**How to Run**



\# clone the repo

git clone https://github.com/your-username/fraud-detection-fintech.git

cd fraud-detection-fintech



\# install dependencies

pip install -r requirements.txt



\# run the notebook

jupyter notebook



