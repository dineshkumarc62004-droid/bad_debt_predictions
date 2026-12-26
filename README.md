# Bad-Debt Prediction

## Work flow
Sample data -> Cleaning (missing values, imbalance) -> Train and compare 5 algorithms
-> Save CatBoost + HistGradientBoosting -> FastAPI (app.py) -> HTML/CSS page
-> Docker (pack) -> Railway (run online) -> Live link

App flow: Customer ID -> Details -> Raw risk score -> Confidence interval -> Verdict

# Bad Debt Prediction System

## 1. Run the Project in VS Code

### Prerequisites
1. Install Python 3.13.
2. Install Visual Studio Code.
3. Install the Python extension in VS Code.
4. Extract the project ZIP file.
5. Open VS Code and select **File → Open Folder → bad-debt**.
6. Open the terminal using **Terminal → New Terminal**.

### Run the Following Commands

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment (Windows):

```cmd
.venv\Scripts\activate
```

For Mac/Linux:

```bash
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements-train.txt
```

Train the machine learning models:

```bash
python train.py
```

Start the FastAPI application:

```bash
uvicorn app:app --reload
```

Open the application in your browser:

http://127.0.0.1:8000

**Note:** If you encounter a PowerShell execution policy error while activating the virtual environment, run:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
```

## 2. Run the Application Using Docker

Make sure Docker Desktop is installed and running.

Build the Docker image:

```bash
docker build -t bad-debt .
```

Run the Docker container:

```bash
docker run -p 8000:8000 bad-debt
```

The application will be accessible at:

http://localhost:8000

## 3. Deploy the Application Using Railway

**Prerequisite:** Node.js and npm must be installed.

Install the Railway CLI:

```bash
npm install -g @railway/cli
```

Log in to Railway:

```bash
railway login
```

Initialize the Railway project:

```bash
railway init
```

Deploy the application:

```bash
railway up
```

Generate a public domain:

```bash
railway domain
```

After successful deployment, Railway will provide a public URL to access the application online.

## 4. Project Files and Their Responsibilities

- **train.py:** Handles sample data generation, data cleaning, model training, and model performance comparison.
- **app.py:** Implements the FastAPI backend, customer lookup, risk prediction, and reporting functionality.
- **static/index.html:** Contains the frontend interface developed using HTML, CSS, and JavaScript.
- **models/:** Stores trained models and supporting files, including model.pkl, customers.csv, and metrics.json.
- **Dockerfile:** Contains the instructions required to build the Docker image.

## 5. Project Explanation for the Mentor

### 1. Problem Statement

Businesses may experience financial losses when they sell products or provide services to customers who fail to make their payments.

The objective of this project is to identify customers with a higher risk of bad debt before making a business decision.

### 2. Dataset

- Generated 1,000 synthetic customer records.
- Used six input features for prediction.
- The dataset was created for demonstration purposes.
- It does not contain real company or customer information.

### 3. Data Cleaning

- Identified missing values in the income feature.
- Boosting algorithms can handle missing values directly.
- Median imputation was applied for Logistic Regression and Random Forest.

### 4. Class Imbalance Handling

Approximately 28% of the customers belong to the bad debt class.

Class weights were applied during model training to address the class imbalance.

### 5. Model Training and Comparison

Five machine learning algorithms were trained and compared:

1. Logistic Regression
2. Random Forest
3. XGBoost
4. CatBoost
5. HistGradientBoosting

Logistic Regression achieved the highest ROC-AUC score on the sample dataset.

This result was expected because the synthetic dataset was generated using a relatively simple linear formula.

As specified in the session task, CatBoost and HistGradientBoosting were selected for the application, and their prediction scores were averaged.

### 6. Raw Risk Score

The application displays the individual model scores and the CatBoost raw log-odds.

Since class weights were used during training, these scores should not be interpreted as calibrated probabilities.

They are treated as risk scores for demonstration purposes.

### 7. Confidence Interval

- The training data was resampled 25 times.
- A total of 25 pairs of models were trained.
- The 5th and 95th percentiles were calculated.
- These values represent a 90% empirical uncertainty interval.

A wider interval indicates greater variation in model predictions.

### 8. Final Verdict

The application uses a 50% risk threshold.

- Risk score greater than or equal to 50%: Bad Debt.
- If the uncertainty interval crosses the 50% threshold: Manual Review.

### 9. Feature Importance

Credit Score was identified as the most influential feature in the sample model.

The feature importance details are available in:

`models/metrics.json`

### 10. Customer Report

The application provides a downloadable CSV report containing risk predictions for all customers.

API endpoint:

`/report`

### 11. Docker and Railway

- **Docker:** Packages the application and its dependencies into a portable container, similar to packing everything into a lunchbox.
- **Railway:** Hosts the application online and makes it accessible through a public URL.

### 12. Current Project Limitations

- The application uses synthetic demonstration data.
- User authentication and login functionality have not been implemented.
- Production-level security has not been implemented.
- Model performance has not been validated using real-world customer data.

This project is currently intended for educational and demonstration purposes only.

## 6. Video Demonstration (Single Take – No Cuts)

The video demonstration should follow these steps:

1. Open the deployed application using the live URL.
2. Enter a Customer ID.
3. Click the **Check Customer** button.
4. Display the customer details.
5. Show the raw risk score.
6. Display the confidence interval.
7. Explain the final prediction verdict.
8. Complete the demonstration by showing the final prediction result.

The entire demonstration should be recorded in a single take without editing or cuts.
