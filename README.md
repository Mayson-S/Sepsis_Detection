# Sepsis Early Detection

**An academic project that combines clinical rule-based scoring and machine learning to support early sepsis risk assessment in ICU patients.**

The project uses MIMIC-III clinical data to develop and compare two approaches to risk assessment: a clinical rule-based method and a Logistic Regression model. It also provides a FastAPI backend and a Streamlit interface for exploring patient information and risk results.

> **Project status:** Academic prototype for demonstration and evaluation. It is not a medical device and must not be used to make clinical decisions.

## Project Highlights

- Processes ICU data using the first 24 hours of each ICU stay.
- Creates clinical features for sepsis risk assessment.
- Calculates risk scores and assigns Low, Medium, or High risk categories using a rule-based approach.
- Trains and evaluates a Logistic Regression model.
- Compares the rule-based approach and machine learning model using Accuracy, Precision, Recall, and F1-score.
- Provides API endpoints through FastAPI.
- Includes a Streamlit dashboard to search, review, analyze, and compare patients.
- Supports manual patient entry with an additional qualitative AI-generated assessment.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data processing | pandas, NumPy |
| Machine learning | scikit-learn, Logistic Regression |
| Backend | FastAPI, Uvicorn |
| User interface | Streamlit |
| Visualization | Plotly |
| AI integration | OpenAI API |
| Development environment | Google Colab, Google Drive |

## System Workflow

1. **Data preparation:** Load and process the required MIMIC-III tables, select the first 24 hours of each ICU stay, and perform feature engineering.
2. **Rule-based assessment:** Calculate a clinical risk score and assign a Low, Medium, or High risk category.
3. **Model training:** Train a Logistic Regression model using the processed dataset.
4. **Model evaluation:** Compare model performance with the rule-based approach using standard classification metrics.
5. **Backend and interface:** Serve predictions and patient-related information through FastAPI and present the results in a Streamlit application.

## Application Features

The Streamlit interface contains six main pages:

- **Dashboard** – Overview of patients, sepsis cases, risk distribution, and high-risk records.
- **Add New Patient** – Enter patient details and clinical measurements for an assessment.
- **Patient Search** – Find a patient using an ICU Stay ID and view the available assessment information.
- **Patient Risk Analysis** – Run a temporary risk analysis using manually entered clinical values.
- **Patient Comparison** – Compare two patients and their risk assessments side by side.
- **Model Comparison** – Review performance metrics for the rule-based approach and Logistic Regression.

## Repository Contents

| File / Folder | Description |
|---|---|
| `source_code.zip` | Contains the original Google Colab notebook, `SepsisDetection_2026.ipynb`. |
| `requirements.txt` | Python dependencies used by the project. |
| `User Manual.pdf` | Instructions for setup, execution, and system usage. |
| `docs/User_Guide.md` | Illustrated guide to the six Streamlit pages. |
| `images/` | Screenshots used in the illustrated guide. |

## Getting Started

The project was developed for **Google Colab** and uses Google Drive for the dataset and generated files.

1. Download `source_code.zip` from this repository and extract `SepsisDetection_2026.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/) and upload the notebook.
3. Obtain authorized access to MIMIC-III through [PhysioNet](https://physionet.org/content/mimiciii/1.4/) and prepare the required CSV files in Google Drive.
4. Configure the required `OPENAI_API_KEY` secret in Google Colab for the current Stage 4 execution flow.
5. Run the notebook cells in order, following the instructions in the user manual.

For complete setup and execution instructions, see [User Manual.pdf](User%20Manual.pdf).

## Dataset and Privacy

MIMIC-III is a restricted-access clinical dataset and is **not included** in this repository. Access requires approval through PhysioNet and compliance with its credentialing, training, and data-use requirements.

Do not upload MIMIC-III files, patient-level records, API keys, or other sensitive information to this public repository.

## Documentation

- [User Manual (PDF)](User%20Manual.pdf) – setup, configuration, execution, and usage instructions.
- [Illustrated User Guide](docs/User_Guide.md) – screenshots and explanations of the application interface.

## Limitations

This project is an academic prototype. Its outputs are intended for software demonstration and model evaluation only. They are not a diagnosis, treatment recommendation, or substitute for professional clinical judgment. Model performance depends on the data and evaluation procedure used in the project.

## License

No open-source license has been assigned to this repository. All rights remain subject to applicable copyright and reuse restrictions.
