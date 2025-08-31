
# 🚀 MLOps Diabetes Prediction API

This project demonstrates an **MLOps workflow** for building, deploying, and managing a **Diabetes Prediction model**. It includes **model training, versioned Docker deployment, Kubernetes orchestration, and CI/CD automation with GitHub Actions**.

---

## 📌 Features

* Train **Random Forest classifier** for diabetes prediction
* Save and version **trained ML models** (`.pkl`)
* Containerize the API using **Docker**
* Deploy on **Kubernetes** (supports kind or cloud clusters)
* Automate **CI/CD pipeline** using GitHub Actions
* Manage secrets securely (**DockerHub credentials, API keys**)
* Support for **rollbacks, health checks, and versioned images**

---

## 📂 Project Structure

```
MLOPS-Diabetes-Prediction-FastAPI-RandomForest/
├── .github/workflows/
│   └── deploy.yml              # GitHub Actions workflow for deployment
├── .dockerignore              # Files to exclude from Docker builds
├── .gitignore                 # Git ignore rules
├── Dockerfile                 # Docker container configuration
├── k8s-deploy.yml             # Kubernetes deployment configuration
├── main.py                    # Main application/API entry point
├── README.md                  # Project documentation (this file)
├── requirements.txt           # Python dependencies
└── train.py                   # Model training script
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/MLOPS-Diabetes-Prediction-FastAPI-RandomForest.git

cd MLOPS-Diabetes-Prediction-FastAPI-RandomForest

# Install dependencies
pip install -r requirements.txt

# Launch API locally
uvicorn main:app --reload
```

---

## 🚀 Usage

1. **Train the model**:

```bash
python train.py
```

2. **Run the FastAPI server**:

```bash
uvicorn main:app --reload
```

3. **Send requests**:

* `GET /` → Check API health
* `POST /predict` → Send JSON input:

```json
{
  "Pregnancies": 2,
  "Glucose": 120,
  "BloodPressure": 70,
  "BMI": 28.5,
  "Age": 33
}
```

* Response:

```json
{
  "diabetic": false
}
```

4. **Deploy on Kubernetes** (using GitHub Actions CI/CD)

   * Automated pipeline builds Docker image, pushes to DockerHub, applies manifests to cluster, and manages secrets.

---

## 📊 Example Output

```
API Response: {"diabetic": true}
Model Accuracy: 0.92
```

---

## 🛠️ Tech Stack

* Python 3.8+
* FastAPI
* scikit-learn, pandas, numpy
* Docker, Kubernetes (kind / EKS / GKE / AKS)
* GitHub Actions (CI/CD)

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | MLOps & DevOps*

---
