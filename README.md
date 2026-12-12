# Fall-2026-DSBA-6165-Group-9
Group -9 Project Repo

# Clinical Trial Named Entity Recognition (NER)

## Project Overview

This project explores Named Entity Recognition (NER) for extracting structured information from clinical trial text using natural language processing and deep learning.

The project follows a multi-stage workflow, progressing from exploratory data analysis and preprocessing to baseline sequence labeling, transformer-based modeling, and entity-value linking.

## Project Workflow

### Stage 3: Exploratory Data Analysis and Preprocessing
- Load clinical trial text and BRAT annotations.
- Examine entity distributions and dataset characteristics.
- Prepare annotated text for sequence labeling.
- Create training, validation, and testing datasets.

**Notebook:** `01_eda_preprocessing.ipynb`

### Stage 4: Baseline BiLSTM Model
- Develop a BiLSTM-based sequence labeling model.
- Train and evaluate the baseline.
- Analyze prediction errors and model limitations.

**Notebook:** `02_baseline_bilstm (Stage 4).ipynb`

### Stage 5: BioBERT and Entity-Value Linking
- Fine-tune BioBERT for clinical named entity recognition.
- Evaluate the transformer-based model.
- Compare BioBERT with the BiLSTM baseline.
- Explore structured entity-value linking.

**Notebook:** `03_Stage_5.ipynb`

## Model Performance

| Model | F1 Score |
|---|---:|
| BiLSTM Baseline | 0.4802 |
| BioBERT | 0.6647 |

BioBERT achieved an improvement of approximately 18.45 percentage points in F1 score over the baseline.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Pandas and NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Repository Structure

- `01_eda_preprocessing.ipynb` — Data exploration and preprocessing
- `02_baseline_bilstm (Stage 4).ipynb` — Baseline modeling
- `03_Stage_5.ipynb` — BioBERT and entity-value linking
- `src/data_loader.py` — BRAT annotation and document loading
- `requirements.txt` — Python dependencies
- `README.md` — Project documentation

## Getting Started

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks in stage order, ensuring that the required dataset files and paths are available in the execution environment.

## Conclusion

The project demonstrates the progression from a recurrent neural network baseline to a domain-specific transformer model for clinical NER. The results indicate stronger entity recognition performance with BioBERT, while entity-value linking extends the work toward structured information extraction.
