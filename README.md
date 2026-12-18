# Task3_Model_Deployment
# Breast Cancer Prediction API – Model Deployment

## Internship
**Organization:** Alfido Tech  
**Task:** Task 3 – Model Deployment (API & Containerization)  
**Student:** Radhamita Debnath  
**Course:** BCA (IBM), 3rd Semester  
**University:** Assam down town University  

---

## 1. Project Overview

This project demonstrates the deployment of a Machine Learning model through a REST API using FastAPI. A trained Logistic Regression model is used to predict whether a breast tumour is **Malignant or Benign** based on 30 numerical input features.

The API is developed using FastAPI and hosted for testing through Google Colab and ngrok.

## 2. Objectives

- Load a previously trained Machine Learning model.
- Develop a REST API using FastAPI.
- Create endpoints for prediction and API status.
- Test API responses using Swagger UI.
- Generate a public URL using ngrok.
- Prepare Docker configuration for containerization.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Scikit-learn | Machine Learning model |
| Logistic Regression | Classification algorithm |
| Joblib | Model loading |
| FastAPI | REST API development |
| Uvicorn | API server |
| Google Colab | Development environment |
| ngrok | Public API access |
| Docker | Containerization configuration |

## 4. Dataset

**Dataset:** Breast Cancer Wisconsin (Diagnostic) Dataset

The dataset contains 30 numerical features describing cell nuclei characteristics.

The model predicts two classes:

- **Malignant (0)**
- **Benign (1)**

## 5. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Displays API welcome message |
| GET | `/health` | Checks API and model status |
| GET | `/features` | Returns the required feature names |
| POST | `/predict` | Predicts the tumour classification |

## 6. Model Information

- Algorithm: Logistic Regression
- Model file: `breast_cancer_model.pkl`
- Model loading: Joblib
- Input features: 30
- Output: Malignant or Benign

## 7. Installation and Execution

### Step 1: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Start the API

```bash
uvicorn api:app --host 0.0.0.0 --port 8000
```

### Step 3: Open Swagger UI

Visit:

```text
http://127.0.0.1:8000/docs
```

Use Swagger UI to test the available API endpoints.

## 8. Docker Configuration

A Dockerfile and requirements.txt were prepared to support containerization.

To build the Docker image:

```bash
docker build -t breast-cancer-api .
```

To run the container:

```bash
docker run -p 8000:8000 breast-cancer-api
```

**Note:** Docker configuration was prepared as part of this task. The Docker build and container execution should only be considered completed after successful testing.

## 9. Testing and Results

The API was tested through its available endpoints.

- The homepage returned a successful welcome message.
- The FastAPI server started successfully using Uvicorn.
- The prediction endpoint returned HTTP 200.
- The sample prediction returned **Malignant (0)**.

The prediction is an educational demonstration and must not be used for medical diagnosis.

## 10. Project Links

- **Google Colab Notebook:** [Paste your Colab link here]
- **GitHub Repository:** [Paste your GitHub repository link here]
- **API Public URL:** [Paste your ngrok URL here]

## 11. Conclusion

This project demonstrates how a trained Machine Learning model can be integrated into a REST API using FastAPI. It provides an understanding of model loading, API development, endpoint testing, public access through ngrok, and Docker configuration.

## 12. Future Scope

- Deploy the API on a cloud platform.
- Develop a web-based user interface.
- Improve prediction performance through model evaluation.
- Implement authentication and API security.
- Complete and test Docker-based deployment.

---

**Developed by:** Radhamita Debnath  
**Internship Organization:** Alfido Tech
