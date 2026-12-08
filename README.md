# Diabetic-Retinopathy-Severity-Grading
# Diabetic Retinopathy Severity Grading

This repository contains a Kaggle/Colab notebook for fine-tuning EfficientNet-B0 on the
APTOS 2019 Blindness Detection training labels and images.

## Deliverables

- `dr_grading.ipynb` - top-to-bottom training and evaluation notebook
- `splits/train.csv`, `splits/val.csv`, `splits/test.csv` - fixed stratified splits
- `best_model.pt` - best validation-QWK checkpoint
- `results/metrics.json` - held-out test metrics
- `results/confusion_matrix.png` - test confusion matrix
- `results/gradcam_grid.png` - 12-image Grad-CAM explanation
- `FINDINGS.md` - results and limitations summary

## Run in Kaggle

1. Create a Kaggle Notebook with GPU and Internet enabled.
2. Add the `aptos2019-blindness-detection` competition dataset.
3. Upload or open `dr_grading.ipynb` in the notebook.
4. Run all cells from top to bottom.

The notebook expects the Kaggle dataset at
`/kaggle/input/aptos2019-blindness-detection/`. It only uses `train.csv` and
`train_images`; the hidden-label `test_images` directory is never used.

## Run in Colab

Upload `kaggle.json`, download the competition through the Kaggle API, unzip it,
and set `KAGGLE_DATA_ROOT` to the extracted competition directory before running
the notebook.

This is a research and learning prototype, not a medical device. It must not be
used for diagnosis or referral decisions.