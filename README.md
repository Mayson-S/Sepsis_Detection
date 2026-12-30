# Sepsis Early Detection

Academic project for early sepsis risk detection using a rule-based approach and Logistic Regression, with a FastAPI backend and a Streamlit interface.

> This repository contains the original project notebook and its user manual. It documents the existing academic project; it is not a reimplementation or a claim of clinical validation.

## Repository contents

- `notebooks/SepsisDetection_2026.ipynb` — original Google Colab/Jupyter notebook containing the project workflow.
- `docs/User_Manual.pdf` — user manual for the project.
- `requirements.txt` — Python packages imported by the notebook.
- `.gitignore` — excludes local data, generated model files, and secrets from Git.

## Project workflow

The notebook includes data preparation using MIMIC-III, rule-based sepsis detection, Logistic Regression training and comparison, a FastAPI backend, optional OpenAI integration, and Streamlit interface code. Run the notebook cells in order and follow the explanatory markdown inside it.

## Requirements

- A Google account for Google Colab and Google Drive.
- Python 3 and the packages listed in `requirements.txt`.
- Authorized access to the MIMIC-III dataset and the required files in the directory structure expected by the notebook.
- An OpenAI API key only if you intend to run the optional OpenAI integration.

### Dataset access and privacy

MIMIC-III is a restricted-access dataset. This repository does not include the dataset. Obtain access through the official PhysioNet process and comply with its credentialing, training, and data-use requirements. Do not upload MIMIC-III data, patient-level records, or other restricted files to this public repository.

## Run the notebook in Google Colab

1. Download or clone this repository.
2. Open `notebooks/SepsisDetection_2026.ipynb` in Google Colab using **File → Upload notebook**, or open it from your Google Drive after uploading the repository.
3. Make sure you have authorized access to MIMIC-III and have placed the dataset files in Google Drive in the locations expected by the notebook. Review the data-loading cells and update paths only where necessary for your own Drive layout.
4. Install dependencies. In Colab, run the following from the repository directory (adjust the path if needed):

   ```python
   !pip install -r requirements.txt
   ```

5. Run the notebook cells from top to bottom. The notebook mounts Google Drive and builds intermediate tables and outputs as described in its markdown.
6. For the optional OpenAI integration, configure the API key using Colab Secrets. The notebook uses `google.colab.userdata`. Do not paste the key into a notebook cell or commit it to GitHub.

## User manual

See [User Manual](docs/User_Manual.pdf) for the project's usage instructions.

## Important notes

- This is an academic decision-support project, not a medical device. Its outputs must not be used as a substitute for professional clinical judgment.
- The repository does not include restricted clinical data or generated patient-level output files.
- Package versions were not pinned because the original notebook did not specify a complete reproducible environment.
- The notebook uses Google Colab-specific modules and runtime features; it is not a standalone local command-line application.

## License

No license has been assigned. Unless a license is added, the repository's contents remain subject to applicable copyright and reuse restrictions. Confirm authorship and permissions before adding an open-source license.
