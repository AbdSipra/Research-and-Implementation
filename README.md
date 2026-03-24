# Traffic Sign Recognition System Using CNN

This repository contains a research-oriented implementation of a CNN-based traffic sign recognition system inspired by a published paper and evaluated on the GTSRB dataset.

The project focuses on reproducing the original approach, understanding its components, and comparing the reproduced performance against the paper's reported results.

## What This Project Includes

- Dataset preparation for GTSRB
- CNN model implementation in PyTorch
- Training, validation, and testing workflow
- Learning-rate scheduling
- Confusion matrix and classification report
- Training curve visualization
- Reference paper included in the repository

## Results Highlight

According to the notebook outputs:

- Validation accuracy reached approximately `99.48%`
- Test accuracy reached approximately `95.53%`

The notebook also includes a second phase using FGSM-based adversarial training, where the model maintains strong clean accuracy while improving robustness against perturbed inputs.

## Files

- `cnn_traffic_sign_research.ipynb` - main notebook
- `reference_paper.pdf` - paper used as the research reference

## Tech Stack

- Python
- PyTorch
- Torchvision
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## How to Run

1. Prepare the GTSRB dataset and update notebook paths if needed.
2. Install the dependencies used in the notebook.
3. Open `cnn_traffic_sign_research.ipynb`.
4. Run the cells in sequence.

## Notes

This repository is best understood as a research reproduction notebook. It is useful for demonstrating experimentation, implementation, and evaluation rather than production deployment.
