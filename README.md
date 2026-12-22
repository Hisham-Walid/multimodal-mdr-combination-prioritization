# Multimodal Deep Learning for MDR Combination Prioritization

This project explores whether combining drug structure, pathogen genome, and patient clinical data can predict synergistic antibiotic pairs better than single-modality models.

The implementation uses TensorFlow/Keras and compares modality-specific baselines with a multimodal cross-attention model.

> **Important:** The dataset is synthetic. The results demonstrate the modeling workflow on data designed to require multimodal fusion; they do not establish conclusions about real antibiotics or clinical treatment.

## Project files

- `multimodal_mdr_synergy_model.ipynb` — executable Jupyter notebook containing data generation, models, training, and evaluation.
- `multimodal_mdr_synergy_report.pdf` — rendered project report.

## Model overview

- Drug molecular graphs are encoded with a graph neural network.
- Genome features are encoded with a one-dimensional convolutional network.
- Clinical features are encoded with a multilayer perceptron.
- Cross-attention fuses drug and context representations.

## Setup

Create a Python environment and install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Then open `multimodal_mdr_synergy_model.ipynb` in JupyterLab, Jupyter Notebook, or Google Colab and run the cells in order. Keep `QUICK = True` for a short test run; use `QUICK = False` for the full comparison.

## Evaluation design

The default split keeps complete drug pairs in only one of the training, validation, or test sets to reduce memorization leakage. The notebook also supports holding out entire isolates.
