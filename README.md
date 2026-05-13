# Credit Card Fraud Detection using Random Forest

A Machine Learning-based Credit Card Fraud Detection System developed using Python, Tkinter, and Scikit-learn. This project detects fraudulent credit card transactions using multiple machine learning algorithms such as Random Forest, Logistic Regression, and Decision Tree. The system provides a simple GUI where users can upload datasets, train models, and evaluate prediction accuracy.

##  Project Overview

Credit card fraud has become a major issue in digital banking and online transactions. Fraudulent activities can cause huge financial losses for both customers and financial institutions.

This project uses Machine Learning algorithms to analyze transaction datasets and classify transactions as:

- Legitimate Transaction
- Fraudulent Transaction

Among all implemented algorithms, the Random Forest Algorithm achieved the highest accuracy.

##  Features

- Upload Credit Card Transaction Dataset
- Data Preprocessing and Cleaning
- Train/Test Dataset Generation
- Fraud Detection using:
  - Random Forest Algorithm
  - Logistic Regression
  - Decision Tree
- Accuracy Comparison of Algorithms
- Confusion Matrix Visualization
- Simple Graphical User Interface using Tkinter

##  Technologies Used

### Programming Language
- Python

### Libraries Used
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Tkinter

##  Project Modules

1. **Dataset Upload Module**
   - Allows the user to upload the credit card transaction dataset.

2. **Preprocessing & Train-Test Module**
   - Cleans and preprocesses the dataset
   - Splits data into training and testing sets

3. **Random Forest Module**
   - Main fraud detection model used for classification.

4. **Logistic Regression Module**
   - Used for comparison of performance and accuracy.

5. **Decision Tree Module**
   - Used for transaction classification and evaluation.

##  Algorithms Used

###  Random Forest
- Main algorithm used in the project
- Builds multiple decision trees
- Uses majority voting for prediction
- Provides highest accuracy

### Logistic Regression
- Binary classification algorithm
- Used to classify fraud and normal transactions

###  Decision Tree
- Tree-based classification method
- Easy to understand and interpret

##  Model Accuracy

| Algorithm          | Accuracy |
|--------------------|----------|
| Logistic Regression| 99.91%  |
| Decision Tree     | 99.92%  |
| Random Forest     | 99.95%  |

✅ Random Forest provided the best performance among all algorithms.

##  Performance Evaluation

The project evaluates the model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

##  User Interface

The application provides a simple GUI using Tkinter with buttons for:

- Upload Dataset
- Generate Train/Test Model
- Execute Random Forest
- Execute Logistic Regression
- Execute Decision Tree

##  Dataset

The dataset contains credit card transaction details including transaction-related features used for fraud detection.

Example:

- Transaction Amount
- Transaction Time
- Other anonymized transaction features

##  How to Run the Project

### Step 1: Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Step 2: Run the Python File
```bash
python fraud_detection.py
```

### Step 3: Upload Dataset
- Click on Upload Data
- Select the CSV dataset file

### Step 4: Generate Model
- Click on Generate Train/Test Model

### Step 5: Run Algorithms
Execute:
- Random Forest
- Logistic Regression
- Decision Tree

### Step 6: View Results
- Accuracy scores
- Confusion matrix
- Prediction results

##  System Requirements

- Operating System: Windows / Linux / macOS
- RAM: Minimum 4GB
- Processor: Intel i3 or above
- Python 3.x

## Advantages

- High accuracy in fraud detection
- Handles large datasets efficiently
- Reduces overfitting
- Fast prediction capability
- User-friendly interface

##  Limitations

- Requires computational resources
- Needs proper parameter tuning
- Large datasets may increase training time


## Future Scope

- Real-time fraud monitoring system
- Deep Learning integration
- Improved feature engineering
- Deployment as a web application
- Integration with banking systems

## References

- Enhancing Credit Card Fraud Detection with Machine Learning and Deep Learning
- Machine Learning Methods for Credit Card Fraud Detection
- Credit Card Fraud Detection using Random Forest Algorithm
- AI-based Fraud Detection Techniques
- Deep Learning Approaches for Fraud Detection


## Conclusion

This project successfully demonstrates the use of Machine Learning techniques for detecting fraudulent credit card transactions. The Random Forest algorithm achieved the best performance with high accuracy and reliability, making it highly suitable for fraud detection systems in modern banking applications.