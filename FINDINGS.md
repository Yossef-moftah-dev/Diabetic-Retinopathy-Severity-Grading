# Findings

## Status

Training results are not reported here yet because this workspace has neither the
Kaggle competition data nor a configured Kaggle credential/GPU environment.
The notebook writes this summary automatically after a completed held-out test
evaluation and replaces this status section with the actual results.

## Method

The intended method uses the APTOS 2019 `train.csv` and `train_images` only.
It creates a fixed, stratified 70/15/15 train/validation/test split with seed 42,
preprocesses images to 256 x 256 pixels with border cropping, and fine-tunes
EfficientNet-B0 for 5-grade classification. Validation quadratic weighted kappa
controls checkpoint selection. A weighted random sampler addresses class
imbalance.

## Evaluation

The notebook reports test quadratic weighted kappa, accuracy, per-grade recall,
counts in the confusion matrix, and referable-DR sensitivity, specificity, and
AUC. The test set is evaluated once after all model and threshold decisions have
been made on the validation set.

## Limitations

- The project uses one public dataset only, with no external validation.
- Patient IDs are unavailable, so the split is image-level rather than patient-level.
- The images are resized to 256 x 256 pixels.
- These results must not be used for diagnosis or referral decisions.
