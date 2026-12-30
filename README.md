# Sepsis Early Detection

An academic project for early sepsis risk detection using MIMIC-III clinical data. The system combines a clinical rule-based risk scoring approach with a Logistic Regression model, and provides a FastAPI backend and a Streamlit user interface.

This repository contains the project's source-code notebook, user manual, and Python dependency list. The project was developed and is intended to run in Google Colab.

## Repository Contents

| File | Description |
|---|---|
| `source_code.zip` | ZIP archive containing the original Google Colab/Jupyter Notebook (`SepsisDetection_2026.ipynb`). |
| `User Manual.pdf` | User manual with installation, configuration, execution, and interface instructions. |
| `requirements.txt` | List of Python packages used by the project. |
| `.gitignore` | Excludes local data, generated files, and sensitive information from Git. |
| `README.md` | Project overview and instructions. |

## System Overview

The system processes MIMIC-III ICU data and includes the following stages:

1. **Data Preparation (Stage 2):** Loads and processes the clinical tables, selects the first 24 hours of each ICU stay, performs feature engineering, and creates a master dataset.
2. **Rule-Based Detection (Stage 3):** Calculates a sepsis risk score and assigns a risk category: Low, Medium, or High.
3. **Machine Learning (Stage 3.5):** Trains and evaluates a Logistic Regression model.
4. **Model Comparison (Stage 3.6):** Compares the rule-based approach and Logistic Regression using common performance metrics.
5. **Backend (Stage 4):** Creates a FastAPI server with REST API endpoints for predictions, patient information, statistics, and model comparison.
6. **Frontend (Stage 5):** Creates a Streamlit interface for viewing, searching, analyzing, and comparing patients.

The project also includes an OpenAI integration for generating qualitative risk assessments for manually added patients.

## Requirements

- A Google account with access to Google Colab and Google Drive.
- Python 3 (provided by the Google Colab environment).
- Authorized access to the MIMIC-III v1.4 dataset through PhysioNet.
- The required MIMIC-III CSV files.
- An OpenAI API key configured through Google Colab Secrets for the current Stage 4 execution flow.

The main Python packages are listed in `requirements.txt`, including pandas, numpy, scikit-learn, joblib, FastAPI, Uvicorn, OpenAI, Streamlit, and Plotly.

## Dataset Access and Setup

MIMIC-III is a restricted-access clinical dataset. It is **not included** in this repository.

Users must obtain authorized access through PhysioNet and comply with its credentialing, training, and data-use requirements.

The notebook expects the original CSV files to be available in Google Drive under:

`/content/drive/MyDrive/dataset/`

Required files:

- `PATIENTS.csv`
- `ADMISSIONS.csv`
- `ICUSTAYS.csv`
- `D_LABITEMS.csv`
- `DIAGNOSES_ICD.csv`
- `CHARTEVENTS.csv`
- `LABEVENTS.csv`
- `PRESCRIPTIONS.csv`

Do not upload MIMIC-III data, patient-level records, or other restricted clinical information to this public repository.

## How to Run the Project

### 1. Download the Source Code

Download `source_code.zip` from this repository and extract its contents.

The archive contains the original notebook:

`SepsisDetection_2026.ipynb`

### 2. Open Google Colab

Open [Google Colab](https://colab.research.google.com/) and upload the notebook using:

**File → Upload notebook**

### 3. Prepare Google Drive

- Make sure you have authorized access to MIMIC-III.
- Upload the required CSV files to the dataset directory in Google Drive:
  `/content/drive/MyDrive/dataset/`
- The notebook creates and uses a `cache` directory in Google Drive to store processed data and generated outputs.

### 4. Configure the OpenAI API Key

Before running Stage 4, configure a Colab Secret named:

`OPENAI_API_KEY`

Add your own API key as its value and allow notebook access to the secret.

**Important:** In the current notebook implementation, the Stage 4 OpenAI configuration cell stops with an error if the secret is missing, even if you do not intend to use the AI assessment feature.

Never paste an API key directly into the notebook or upload it to GitHub.

### 5. Run the Notebook

Run the notebook cells in order, from top to bottom.

The main execution stages are:

`Stage 2 → Stage 3 → Stage 3.5 → Stage 3.6 → Stage 4 → Stage 5`

Some stages may take considerable time during the first run because large clinical tables must be processed. Subsequent runs can use cached files stored in Google Drive.

### 6. Access the Application

After Stage 4 starts the FastAPI server and Stage 5 starts Streamlit, the notebook provides public proxy URLs.

Open the Streamlit URL in your browser to access the application.

## User Manual and Illustrated Interface Guide

For detailed instructions on installation, configuration, execution, and system usage, see the user manual:

[**User Manual.pdf**](User%20Manual.pdf)

For a visual walkthrough of the Streamlit application, including screenshots and explanations of all six interface pages, see:

[**Illustrated User Guide – View Screenshots**](docs/User_Guide.md)
## Important Notes

- This is an academic project and a prototype for sepsis risk assessment. It is not a certified medical device and must not be used as a substitute for professional clinical judgment.
- The repository does not contain the MIMIC-III dataset or patient-level clinical records.
- Generated data, cache files, and trained model artifacts are created during execution and stored in Google Drive.
- The notebook relies on Google Colab-specific features and is not designed as a standalone local application.
- The public proxy URLs generated by Colab are intended for the active runtime session.

## License

No open-source license has been assigned to this repository. All rights remain subject to applicable copyright and reuse restrictions.
