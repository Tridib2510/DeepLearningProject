Customer Churn Prediction Using Artificial Neural Networks (ANN)
 
This repository contains an End-to-End Deep Learning project for predicting customer churn using an Artificial Neural Network (ANN). This project was completed in collaboration with Krish Naik.

📝 Project Overview

Customer churn prediction is crucial for businesses to retain customers and reduce revenue loss. This project demonstrates:

Data preprocessing and feature engineering

Building and training an ANN model using TensorFlow/Keras

Evaluating model performance using metrics like accuracy, confusion matrix, and ROC-AUC

An end-to-end workflow from raw data to predictive insights

📂 Dataset

The dataset used in this project contains customer information and churn labels. Features include:

Customer demographics (e.g., Geography, Gender, Age)

Account information (e.g., Credit Score, Balance, Tenure)

Customer activity (e.g., Number of Products, HasCrCard, IsActiveMember)

The target variable is:

Exited – indicating whether a customer has churned (1) or not (0)

Source: Public dataset used in the project, details in the notebook.

🛠 Technologies Used

Python 3.x

Pandas, NumPy, Matplotlib, Seaborn (data manipulation & visualization)

Scikit-learn (preprocessing & evaluation)

TensorFlow/Keras (ANN model)

🚀 Project Steps

Data Exploration & Visualization

Analyze feature distributions

Identify correlations and insights

Data Preprocessing

Handle categorical variables using One-Hot Encoding / Label Encoding

Scale numerical features

Model Building

Construct a multi-layer ANN using Keras

Compile and train the model with appropriate loss function and optimizer

Evaluation

Evaluate model using accuracy, confusion matrix, ROC-AUC

Fine-tune hyperparameters to improve performance

Prediction

Make predictions on new customer data

Identify high-risk customers for churn

📈 Results

Achieved high accuracy on test data

Model can effectively predict churn and help businesses take proactive actions

Visualization of predictions and performance metrics included in the notebook

📂 Repository Structure
ANN_Classification_Churn/
│
├── Churn_ANN.ipynb      # Jupyter notebook with full project workflow
├── requirements.txt     # Required Python packages
├── README.md            # Project description
└── Dataset/             # Folder containing dataset files

💻 How to Run

Clone the repository:

git clone https://github.com/Tridib2510/ANN_Classification_Churn.git


Install dependencies:

pip install -r requirements.txt


Open the notebook Churn_ANN.ipynb and run cells sequentially.

🤝 Acknowledgements

Special thanks to Krish Naik for guidance and mentorship

Dataset used is publicly available and cited in the notebook

