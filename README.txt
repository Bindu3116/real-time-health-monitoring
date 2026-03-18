Project: Cardiovascular Disease Prediction
Group Name: Foxtrot
Date: April 28, 2025
Group Members:
- Akanksha Ojha
- Bindu Chandra Shekhar Reddy
- Pravallika Dharmavarapu
- Prudhvi Kodali
- Roopal Dixit


Overview
--------
This project implements a machine learning pipeline to predict cardiovascular disease using the cardio_train.csv dataset. The pipeline includes data preprocessing, feature engineering, training multiple models (Random Forest, XGBoost, LightGBM, Decision Tree, KNN, Logistic Regression), and evaluating their performance with metrics and visualizations.

Directory Structure
------------------
project_Foxtrot/
├── src/
│   ├── predict.ipynb                - Jupyter notebook with the main code
│   ├── cardio_train.csv             - Dataset file
|   |── testingsavelmodels.ipynb     - Testing the saved models with sample inputs   
├── models/
│   ├── RandomForest_model.pkl      - Trained Random Forest model
│   ├── XGBoost_model.pkl           - Trained XGBoost model
│   ├── LightGBM_model.pkl          - Trained LightGBM model
│   ├── DecisionTree_model.pkl      - Trained Decision Tree model
│   ├── KNN_model.pkl               - Trained KNN model
│   ├── LogisticRegression_model.pkl - Trained Logistic Regression model
│   ├── scaler.pkl                  - StandardScaler object
├── outputs/
│   ├── correlation_matrix.png      - Correlation matrix plot
│   ├── confusion_matrix_*.png      - Confusion matrices for each model
│   ├── feature_importance_*.png    - Feature importance for Random Forest and XGBoost
│   ├── roc_curves.png              - ROC curves for all models
├── README.txt                      - This file has instructions 
├── requirements.txt                - Python dependencies

Prerequisites
-------------
- Windows 10 or later
- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- Internet connection (for initial package installation)

Setup Instructions
------------------
1. Install Python:
   - Download and install Python 3.9 or later from https://www.python.org/downloads/
   - Ensure 'Add Python to PATH' is checked during installation.

2. Install Jupyter Notebook:
   - Open Command Prompt and run:

3. Install Dependencies:
- Navigate to the project directory in Command Prompt:
- Install required libraries:

4. Verify Dataset:
- Ensure `cardio_train.csv` is present in the `src/` directory.

Running the Project
-------------------
1. Start Jupyter Notebook:
- In Command Prompt, navigate to the project directory:
cd path\to\project_{GroupName}

- A browser window will open with the Jupyter interface.

2. Open and Run the Notebook:
- Navigate to the `src/` directory in the Jupyter interface.
- Open `predict.ipynb`.
- Click 'Run All' in the Jupyter menu to execute all cells.

3. View Outputs:
- The notebook will generate:
- Trained models saved in `models/`
- Plots (correlation matrix, confusion matrices, feature importance, ROC curves) saved in `outputs/`
- Evaluation metrics printed in the notebook output.
- Open the `.png` files in `outputs/` to view visualizations.

4. Test the saved models 
- open testingsavelmodels.ipynb file 
- run the file 
- one can alter the values of the input and run for predictions

Expected Outputs
---------------
- Models: `.pkl` files in `models/` for each trained model and the scaler.
- Plots: `.png` files in `outputs/` including:
- Correlation matrix
- Confusion matrices for each model
- Feature importance for Random Forest and XGBoost
- ROC curves for all models
- Metrics: Accuracy, precision, recall, F1, and AUC-ROC printed for each model.

Troubleshooting
---------------
- If `cardio_train.csv` is missing, download it from a reliable source (e.g., Kaggle) and place it in `src/`.
- If a library fails to install:
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt


Dataset : https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset