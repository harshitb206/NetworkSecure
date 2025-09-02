<img width="1536" height="1024" alt="ChatGPT Image Sep 2, 2025, 07_35_45 PM" src="https://github.com/user-attachments/assets/855ba828-3c36-4995-a8bd-0f7f3bfb192a" />

# 🔒 ThreatHawk: Malware File Detection 🦅

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)  
![FastAPI](https://img.shields.io/badge/FastAPI-API-green?logo=fastapi)  
![MLflow](https://img.shields.io/badge/MLflow-Tracking-orange?logo=mlflow)  
![scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow?logo=scikitlearn)  
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue?logo=postgresql)  

**ThreatHawk** is an *end-to-end Machine Learning project* designed to detect **malicious executables and files**.  
It integrates a **modular ML pipeline, MLflow experiment tracking, and a FastAPI-powered interface** for real-time malware classification.  

---

## 🚀 Features

| Category              | Details                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| **Web App**           | Upload suspicious files (EXE, PDF, DOCX) and get instant predictions.   |
| **ML Pipeline**       | Automated ingestion → validation → feature engineering → training.      |
| **Tracking**          | MLflow + DagsHub logging for metrics, comparisons, and model registry.  |
| **Security Impact**   | Detects malware via **static analysis** before it can execute.          |
| **Reports**           | Export results as CSV or PDF for sharing and audits.                    |

---

## 🏗 Project Architecture

```mermaid
flowchart TD
    A[PostgreSQL Malware Dataset] -->|Data Ingestion| B[Data Validation]
    B --> C[Feature Engineering: Bytes, Opcodes, Entropy]
    C --> D[Model Training]
    D --> E[MLflow Tracking & Registry]
    E --> F[Trained Model Artifacts]
    F --> G[FastAPI Malware Scanner]
    G --> H[Predictions: Benign or Malware]
````

---

## 📂 Repository Structure

```bash
ThreatHawk/
│── app.py                  # FastAPI malware scanner
│── train.py                # Training pipeline trigger
│── requirements.txt        # Dependencies
│── .env                    # PostgreSQL connection string
│── threathawk/             # Core ML modules
│   ├── entity/             # Config & artifact entities
│   ├── utils/              # Helper functions
│   ├── logging/            # Logging system
│   ├── exception/          # Custom errors
│   └── ...
│── data_schema/schema.yaml # Expected feature schema
│── Artifacts/              # Intermediate artifacts
│── final_model/            # Saved best models
```

---

## 🧑‍🔬 Data Schema

The model extracts **static features** from executables & files:

| Feature Type         | Examples                                                       |
| -------------------- | -------------------------------------------------------------- |
| **File Metadata**    | File size, number of sections, header info                     |
| **Entropy Features** | Shannon entropy of file sections                               |
| **Opcode Patterns**  | Opcode frequency, N-grams, control flow instructions           |
| **API Features**     | Number of imports, DLL function calls, string-based indicators |
| **Content Patterns** | Suspicious strings, obfuscated code presence                   |

**Target column**: `Label` → `1 (Malware)` / `0 (Benign)`

---

## ⚙ Getting Started

### 🔑 Prerequisites

* Python 3.10+
* PostgreSQL database with malware dataset
* `.env` file containing:

```env
POSTGRES_URI=your_postgres_connection_string
```

---

### 📥 Installation

```bash
git clone https://github.com/<username>/ThreatHawk.git
cd ThreatHawk
pip install -r requirements.txt
```

---

### ▶ Running the Malware Scanner

```bash
uvicorn app:app --reload
```

Visit: **[http://localhost:8000](http://localhost:8000)**

---

### 🏋 Training the Detection Model

```bash
python train.py
```

* Saves intermediate artifacts under `Artifacts/`
* Best trained model stored in `final_model/model.pkl`
* Training metrics automatically logged to **MLflow + DagsHub**

---

## 📊 Example Dashboard

![Threat Dashboard](https://github.com/<username>/ThreatHawk/assets/dashboard-preview.png)
(*Shows scan results, ML metrics, and prediction outcomes.*)

---

## 🤝 Contribution

Contributions are welcome! 🎉

1. Fork the repo 🍴
2. Create a new branch (`feature-xyz`)
3. Commit changes (`git commit -m "Added xyz feature"`)
4. Push branch (`git push origin feature-xyz`)
5. Open Pull Request 🚀

---

## 📌 Future Improvements

* ✅ Deep learning models (CNNs on raw byte sequences)
* ✅ Add sandbox-based **dynamic analysis**
* ✅ Dockerized deployment with cloud hosting

---

## 🧑‍💻 Author

Harshit Bhatia



