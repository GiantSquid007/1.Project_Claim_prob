🧮 Claim Probability Prediction (GLM)

Predicting the chance of an auto insurance claim using a simple logistic regression (GLM).
Inspired by the CAS Monograph #5: Generalized Linear Models for Insurance Rating.

🚗 What I Did

Built a binary classifier (is_claim: 0/1)

Used features like car age, policyholder age, tenure, and population density

Tried interactions and probability calibration

Evaluated using AUROC and Brier score

📊 Results:
Model gives reasonable, interpretable probabilities (AUROC ≈ 0.59)

📁 Files
1.Project_Claim_prob/
├── Binomial.xlsx                 # Dataset
├── 1. First_Play_Notebook.ipynb  # Main notebook
├── 2. Sklearn code for Notebook 1.ipynb  # Calibrated model
└── DataSet/                      # Supporting data

⚙️ How to Run
git clone https://github.com/GiantSquid007/1.Project_Claim_prob.git
cd 1.Project_Claim_prob
pip install pandas numpy scikit-learn statsmodels matplotlib openpyxl


Then open the notebook in Jupyter and run all cells.

💬 Notes

This is my first hands-on actuarial modeling project — focused on learning GLMs and understanding model behavior rather than high accuracy.

License: MIT
Built with curiosity and learning in mind.
