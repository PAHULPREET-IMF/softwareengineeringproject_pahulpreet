# softwareengineeringproject_pahulpreet
Heart Health Prediction and Management System

A Software engineering-Based Software Application for Preliminary Heart Disease Risk Prediction.

Project Overview

The Heart Health Prediction and Management System is a software engineering project that aims to integrate machine learning with a user-friendly web application to provide preliminary heart disease risk predictions.

The project builds upon an existing machine learning implementation and aims to extend it into a complete application where users can enter health-related parameters, receive prediction results and manage their prediction history.

The system is intended for educational and preliminary risk-assessment purposes only. It does not provide medical diagnosis.

Project Objectives

- Develop a web-based heart health prediction system.
- Integrate machine learning algorithms into a software application.
- Provide an easy-to-use interface for entering health parameters.
- Enable users to view and manage prediction records.
- Apply software engineering practices throughout the development lifecycle.
- Ensure functionality, usability, reliability and maintainability.
- WORKFLOW LATEX LINK:- https://www.overleaf.com/project/6b2386dd90926d1e63c1937e/share#872a52044c31a6f4a7bebe02f1e4bdc0b381627d2ced1327


The initial implementation uses a heart disease dataset containing 303 records and 14 columns, including the target variable.

The existing notebook covers:

- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Data visualization and correlation analysis.
- Categorical data encoding.
- Recursive Feature Elimination (RFE).
- Machine learning model training.
- Model evaluation and comparison.

The following algorithms have been explored:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Decision Tree
4. Random Forest

Model evaluation includes accuracy, confusion matrix, classification report and 10-fold cross-validation.

 Proposed System Features

The planned web application is expected to include:

- User Authentication: Registration and login functionality.
- Health Data Input: Form for entering relevant health parameters.
- Heart Health Prediction: Prediction using the integrated ML model.
- Prediction History: Storage and viewing of previous predictions.
- User Dashboard: A centralized interface for managing user activity.

These features will be implemented and validated during the development phase.

Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | HTML, CSS, JavaScript |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database | SQLite |
| Development Tools | Jupyter Notebook, VS Code |
| Version Control | Git and GitHub |

 Project Structure:-

The repository will follow a modular structure as development progresses.

```text
Heart-Health-Prediction-System/
│
├── dataset/
│   └── heart.csv
│
├── notebooks/
│   └── Heart_Health.ipynb
│
├── app/
│   ├── static/
│   ├── templates/
│   └── app.py
│
├── models/
│   └── model.pkl
│
├── database/
│
├── tests/
│
├── requirements.txt
└── README.md
```

Current Project Status

Phase 1 – Machine Learning Implementation

- Dataset analysis and preprocessing.
- Exploratory data analysis.
- Implementation of classification algorithms.
- Model evaluation and comparison.

Phase 2 – Software Design and Development (Planned)

- Requirement analysis and system design.
- Frontend and backend development.
- Machine learning model integration.
- Database and user management.

Phase 3 – Testing and Deployment (Planned)

- Functional and integration testing.
- Performance and usability evaluation.
- Bug fixing and deployment.
    Running the Existing ML Notebook
1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
```

4. Open the Jupyter Notebook.
5. Ensure the dataset path is correctly configured.
6. Execute the notebook cells sequentially.

The web application setup instructions will be added after backend and frontend implementation.

Future Enhancements

- Improved prediction model evaluation.
- Secure user authentication.
- Personalized health dashboards.
- Prediction history and data management.
- Cloud deployment and scalability.
- Automated testing and continuous integration.


 Information
 Heart Health Prediction and Management System

Pahulpreet Singh Reen

Roll Number: 102203007

Course: Software Engineering (UCS503)

Institute: Thapar Institute of Engineering & Technology

