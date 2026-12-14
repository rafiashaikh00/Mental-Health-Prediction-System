# Mental Health Signal
### An End-to-End Machine Learning Web Application for Student Mental Health Score Prediction

Mental Health Signal is a machine learning-based web application that predicts students' mental health scores using lifestyle habits, academic patterns, stress levels, and social media usage.

The project combines Machine Learning, Python backend development, and frontend technologies to build a complete prediction application.

## Application Preview

### User Input Form
![User Input Form](images/1.input_data.png)

### User Input Form
![User Input Form](images/2.input_data.png)

### Prediction Result
![Mental Health Prediction Result](images/3.output.png)

### FastAPI Documentation
![FastAPI Documentation](images/4.fast_api_doc_sucess.png)

## Project Demo

[Watch the Mental Health Signal Application Demo](proj_demo.mp4)

## Problem Statement

Students' mental well-being can be influenced by several factors, including academic pressure, sleep patterns, physical activity, stress, and social media usage.

Understanding the relationship between these factors can be challenging when multiple variables are involved.

Mental Health Signal uses machine learning to explore these relationships and predict an estimated Mental Health Score based on student-related data.

**Important:** This application is developed for educational and predictive analysis purposes. It is not a medical diagnostic tool and does not replace professional mental health assessment.

## Project Objectives

- Analyze student lifestyle, academic habits, and social media usage.
- Prepare and preprocess data for machine learning.
- Train and compare different regression algorithms.
- Evaluate model performance using regression metrics.
- Select and save the best-performing model.
- Integrate the trained model with a FastAPI backend.
- Build a user-friendly web interface for predictions.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Model Saving | Joblib |
| Development Tools | Jupyter Notebook, VS Code |
| Containerization | Docker |

## Dataset Overview

The project uses a student dataset containing approximately 5,000 records.

### Input Features

The model uses student-related features, including:

- Age
- Study Hours
- Average Daily Usage Hours
- Daily Unlocks
- Physical Activity Hours
- Sleep Hours Per Night
- Stress Level
- Gender
- Academic Level
- Most Used Platform
- Purpose of Use
- Grouped Country

### Target Variable

**Mental_Health_Score**

This is the numerical target variable that the regression models learn to predict.

## Data Preprocessing

The following preprocessing steps were performed:

1. **Data Cleaning:** Prepared the dataset and handled invalid values.
2. **Country Grouping:** Retained the top 10 countries and grouped the remaining countries into an "Other" category.
3. **Skewness Handling:** Applied `log1p` transformation to the positively skewed Study_Hours feature.
4. **Feature Scaling:** Used StandardScaler for numerical features.
5. **Ordinal Encoding:** Encoded Stress_Level while preserving its category order.
6. **One-Hot Encoding:** Converted nominal categorical features into numerical representations.
7. **Train-Test Split:** Divided the dataset into training and testing sets for model evaluation.

A Scikit-learn preprocessing pipeline was used to keep data transformations consistent during training and prediction.

## Machine Learning Algorithms

Three independent regression algorithms were compared:

### 1. Linear Regression
Used as a baseline model to understand the relationship between input features and the target variable.

### 2. Random Forest Regressor
An ensemble learning algorithm that combines multiple decision trees to produce predictions and capture complex relationships in the data.

### 3. Decision Tree Regressor
A tree-based algorithm that makes predictions through a sequence of feature-based decisions.

Additionally, a tuned Random Forest configuration was evaluated using RandomizedSearchCV to examine the impact of hyperparameter optimization.

## Model Evaluation and Comparative Analysis

The models were evaluated using three regression metrics:

- **R² Score:** Measures how well the model explains variation in the target variable. Higher values indicate better performance.
- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted values. Lower is better.
- **Root Mean Squared Error (RMSE):** Measures prediction error while giving more weight to larger errors. Lower is better.

### Performance Comparison

| Model | Testing R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.7398 | 0.5362 | 0.6760 |
| Random Forest (Default) | **0.8780** | **0.3465** | **0.4629** |
| Decision Tree | 0.7470 | 0.4247 | 0.6666 |
| Random Forest (Tuned) | 0.8652 | 0.3687 | 0.4865 |

*Results are from the project's current evaluation. Values are rounded for readability.*

### Final Model Selection

The **Random Forest Regressor (Default)** was selected as the final model.

It achieved:

- The highest Testing R² score of 0.8780.
- The lowest MAE of 0.3465.
- The lowest RMSE of 0.4629.

The Decision Tree achieved an almost perfect training score but a much lower testing score, indicating overfitting.

The tuned Random Forest performed well but did not outperform the default Random Forest on the test dataset.

Based on the comparative evaluation, the default Random Forest pipeline was selected for the final application.

The trained pipeline, including its preprocessing steps, was saved using Joblib as:

`Mental_Health_Model.pkl`

## Application Architecture

The application follows a frontend-backend-machine-learning architecture.

### 1. Frontend — HTML, CSS and JavaScript

Provides the user interface where users enter student-related information and view prediction results.

### 2. Backend — FastAPI

Receives user input from the frontend, prepares the data in the required format, and sends it to the trained machine learning pipeline.

### 3. Machine Learning Model — Random Forest

The saved pipeline processes the input using the same preprocessing steps applied during training and generates the predicted Mental Health Score.

### Prediction Workflow

**User Input → HTML/CSS/JavaScript → FastAPI Backend → Trained ML Pipeline → Predicted Mental Health Score → Frontend Result**

## Project Structure

```text
mental-health-prediction-system/
│
├── images/
│   ├── 1.input_data.png
│   ├── 2.input_data.png
│   ├── 3.output.png
│   └── 4.fast_api_doc_sucess.png
│
├── static/
│   ├── style.css
│   └── script.js
│
├── main.py
├── index.html
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── Mental_Health_Model.pkl
├── ml.ipynb
├── Student Social Media And Mental Health Impact.csv
├── proj_demo.mp4
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.11
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/rafiashaikh00/mental-health-prediction-system.git
```

```bash
cd mental-health-prediction-system
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the FastAPI Application

```bash
python -m uvicorn main:app --reload
```

Application URL:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

### 5. Access the Frontend

Open the application URL in your browser:

`http://127.0.0.1:8000`

The FastAPI backend serves the frontend and its static assets.

## Docker Implementation

The application has been containerized using Docker.

The Docker image was built and tested locally using Docker Desktop.

### Docker Image

The exported Docker image is named:

`mental-health-ai:latest`

The Docker image is provided separately through Google Classroom as:

`mental-health-ai.tar`

**Note:** The Docker image TAR file is not included in this GitHub repository because of its large file size.

### How to Run the Docker Image

1. Download `mental-health-ai.tar` from Google Classroom.
2. Install and open Docker Desktop.
3. Open a terminal in the folder containing the downloaded TAR file.
4. Load the Docker image:

```bash
docker load -i mental-health-ai.tar
```

5. Run the container:

```bash
docker run -d -p 8001:8000 --name mental-health-container mental-health-ai:latest
```

6. Open the application in your browser:

`http://localhost:8001`

The application will now run locally inside a Docker container.

**Requirements:** Docker Desktop must be installed and running on the computer.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and exploratory data analysis.
- Feature engineering and data preprocessing.
- Building Scikit-learn preprocessing pipelines.
- Training and comparing regression algorithms.
- Evaluating models using R², MAE, and RMSE.
- Understanding overfitting and model generalization.
- Saving and loading trained ML pipelines using Joblib.
- Developing backend APIs using FastAPI.
- Connecting a JavaScript frontend with a Python backend.
- Integrating a trained machine learning model into a web application.
- Containerizing a machine learning application using Docker.

## Future Improvements

- Evaluate the model using additional and diverse student datasets.
- Explore further improvements in model generalization.
- Add more detailed prediction insights and visualizations.
- Deploy the application for public access.

## Disclaimer

Mental Health Signal is an educational machine learning project. Its predictions are estimates based on patterns in the available dataset and should not be interpreted as clinical assessments or medical advice.

## Author

**Rafia Sheikh**

BS Computer Science Student

[GitHub Profile](https://github.com/rafiashaikh00)
