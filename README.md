# LoRA ViT BreastMNIST

This repository contains the source code, evaluation metrics, visualization results, and checkpoint documentation for a computational biology paper project using **LoRA (Low-Rank Adaptation)** and **Vision Transformer (ViT)** on the **BreastMNIST** dataset.

The project is organized as a research-oriented repository to support reproducibility, result tracking, and documentation for the related paper.

## Project Overview

This project explores the use of a Vision Transformer-based model with LoRA fine-tuning for medical image classification on BreastMNIST. The repository includes the main experiment notebook, generated plots, evaluation metrics, and documentation for accessing the trained model checkpoints.

Due to large file size, trained checkpoint files are not stored directly in this GitHub repository. Instead, they are stored separately in Google Drive.

## Repository Structure

```text
lora-vit-breastmnist/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── code/
│   └── lora_vit_breastmnist.ipynb
│
├── metrics/
│   └── summary.csv
│
├── plots/
│   ├── confusion_matrices.png
│   ├── efficiency_curve.png
│   ├── metrics_table_extended.png
│   ├── metrics_table.png
│   ├── roc_curves.png
│   └── training_curves.png
│
└── checkpoints/
    └── README.md
```

## Folder Description

* `code/`
  Contains the main Jupyter Notebook used for model training, evaluation, and analysis.

* `metrics/`
  Contains the evaluation summary in CSV format. The main metrics file is:

  ```text
  metrics/summary.csv
  ```

* `plots/`
  Contains generated plots and visualization results from the experiment, including confusion matrices, ROC curves, training curves, efficiency curves, and metric summary tables.

* `checkpoints/`
  Contains documentation for the trained model checkpoint files. The actual `.pt` checkpoint files are not included in this repository due to large file size.

## Checkpoints

The trained model checkpoint files are not included in this GitHub repository because each `.pt` file is approximately **300 MB**.

The checkpoint files are stored separately in Google Drive and can be accessed here:

[Google Drive Checkpoints](https://drive.google.com/drive/folders/15XrimgOOohd2KkBwJSm6567Bz4fvpIaW)

## Requirements

The required Python packages are listed in:

```text
requirements.txt
```

To install the dependencies, run:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/USERNAME/lora-vit-breastmnist.git
   ```

2. Move into the project directory:

   ```bash
   cd lora-vit-breastmnist
   ```

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```text
   code/lora_vit_breastmnist.ipynb
   ```

5. Run the notebook cells sequentially to reproduce the experiment.

## Results

The main evaluation summary is stored in:

```text
metrics/summary.csv
```

Generated visual results can be found in the `plots/` folder.

## Notes

* Large checkpoint files are excluded from this repository using `.gitignore`.
* The checkpoints can be downloaded separately from the Google Drive link provided above.
* If the checkpoint files are needed for inference or further evaluation, place them inside the `checkpoints/` folder after downloading.

## Repository Purpose

This repository was created as supporting material for a computational biology paper project. It serves as a structured archive for the experiment source code, metrics, plots, and checkpoint access documentation.
