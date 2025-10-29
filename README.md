# Statistical Methodology in Medical ML: A Comparative Study

This repository contains the complete materials for my academic research project, **"An Empirical Analysis: Comparing Random Forest and Logistic Regression on Specific Heart Disease Data"**, completed for the JC3007 Scientific Research Methods course.

## 📖 Project Overview

This project demonstrates a full scientific research workflow, focusing on the rigorous application of **statistical hypothesis testing** to compare machine learning model performance. It investigates whether there is a statistically significant difference between Random Forest and Logistic Regression classifiers on the UCI Heart Disease dataset, following proper academic research protocols.

## 🗂️ Repository Structure & File Relationships
├── JC3007_Final_Report_YONGFENG_LIN_50087310.pdf # 📄 Complete 12-page research paper
├── random_forest1.ipynb # 🔬 Random Forest implementation & evaluation
├── logistic_regression1.ipynb # 🔬 Logistic Regression implementation & evaluation
├── performance_metrics.ipynb # 📊 Calculates average performance metrics
├── paired_t_test.ipynb # 📈 Statistical hypothesis testing (Normality + t-test)
└── processed.cleveland.csv # 🗃️ UCI Heart Disease dataset (297 samples)


### File Execution Flow:
1. **Data Preparation**: Both `random_forest1.ipynb` and `logistic_regression1.ipynb` use `processed.cleveland.csv`
2. **Model Training**: Each notebook runs 100 experiments with different random splits
3. **Performance Aggregation**: `performance_metrics.ipynb` computes average scores
4. **Statistical Testing**: `paired_t_test.ipynb` performs Shapiro-Wilk and paired t-tests
5. **Research Documentation**: The PDF paper synthesizes all findings in LaTeX

## 🎯 Key Findings

- **Statistical Significance**: Rejected the null hypothesis using paired t-test (p < 0.05)
- **Performance Difference**: Logistic Regression outperformed Random Forest across all metrics
- **Accuracy**: 82.8% (LR) vs 80.3% (RF)
- **Methodological Insight**: Demonstrated the importance of proper statistical validation in ML comparisons

## 🛠️ Technical Stack

- **Programming**: Python
- **ML Framework**: Scikit-learn
- **Statistical Tests**: Shapiro-Wilk normality test, Paired t-test
- **Documentation**: LaTeX
- **Methodology**: Resampling (100 random splits), Hypothesis testing, Academic research design

## 📚 Research Components

- **Hypothesis Formulation**: Defined clear research questions and null hypotheses
- **Experimental Design**: Controlled resampling methodology with 100 iterations
- **Statistical Rigor**: Applied appropriate normality checks before parametric testing
- **Critical Analysis**: Discussed limitations and counter-intuitive results
- **Academic Writing**: Formal research paper structure with proper citations

## 🎓 Skills Demonstrated

- Scientific research methodology
- Statistical hypothesis testing
- Machine learning model evaluation
- Experimental design for ML
- Academic writing with LaTeX
- Critical analysis and reflection

*This project represents a complete research cycle from hypothesis formulation to statistical conclusion and academic reporting.*
