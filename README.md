# Machine Learning and Artificial Intelligence

## Project Overview

A collection of Python notebooks and scripts exploring introductory classification, dimensionality reduction,
model evaluation, wine-quality prediction, and image processing.

## Features and Flow

- `DataTransactionsandModels.ipynb` compares classifiers on diabetes data.
- `datasetTransactions.ipynb` explores feature scaling, PCA/LDA, and classification/regression workflows.
- `WineQuality.ipynb` trains a multilayer perceptron classifier on red-wine quality data.
- `introToML.py` demonstrates threshold-based sensitivity/specificity calculations.
- `imageProcessing.py` applies sharpening, Otsu thresholding, erosion, connected-component analysis, and plots.

## Technology Stack

- Python notebooks and scripts.
- Imports in the tracked code include NumPy, pandas, Matplotlib, scikit-learn, and OpenCV (`cv2`).
- No dependency manifest or pinned package versions are present.

## Repository Structure

- `*.ipynb`: data/model experiments.
- `introToML.py`: a small threshold-classification example.
- `imageProcessing.py`: image-segmentation and component measurements.

## Setup and Run

Install Python, Jupyter, and the packages used by the code (for example, `numpy`, `pandas`, `matplotlib`,
`scikit-learn`, and `opencv-python`), then open a notebook:

```sh
jupyter lab
```

Run scripts from the repository root with `python introToML.py` or `python imageProcessing.py`.
No automated tests are included.

## Architecture and Integrations

The notebooks run interactively and load CSV data from relative paths. The image script loads a grayscale image
from a relative path and displays intermediate and labeled outputs using Matplotlib.

## Roadmap and Known Limitations

- The referenced `diabetes.csv`, `winequality-red.csv`, and `hucre.png` input files are not present in the
  repository, so those workflows need their datasets before they can run.
- The notebooks and scripts are exploratory examples, not a packaged model or service.
- No TODO/FIXME markers or automated tests were found.

## Verification Required

The required input datasets and compatible Python package versions are not specified or committed.
