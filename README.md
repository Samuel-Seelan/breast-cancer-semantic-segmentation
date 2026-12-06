# Breast Cancer Semantic Segmentation

Pixel-level tissue segmentation of breast cancer histopathology slides, built to help flag clinically critical regions such as tumor, DCIS and angioinvasion. Team project (4 people) for Northeastern's DS4440 neural networks course.

## Results

- Built a multi-class segmentation pipeline over **21 tissue classes**, fine-tuning a pretrained **Swin transformer** encoder with a CNN decoder on about **40K patches from 151 annotated whole-slide images**
- Raised weighted test **mIoU from 0.71 to 0.79** with three staged interventions:
  1. A conditional GAN that synthesized patches to upsample rare classes
  2. A U-Net autoencoder that deblurred inputs
  3. A custom loss adding misclassification and false-negative penalties
- Cut critical-class false negatives (tumor, DCIS, angioinvasion) from **10.5% to 5.3%** with a 21x21 penalty matrix that weights errors by clinical severity and punishes dangerous-to-benign mistakes most heavily

## What's in the notebook

- Patch extraction and filtering, with EDA on class balance, patches per slide and region-of-interest coverage
- Augmentation with Albumentations
- Transformer-based segmentation models in PyTorch (timm, segmentation_models_pytorch, Hugging Face Transformers), trained with cross-entropy plus focal loss
- Evaluation and attention-map visualization

## Stack

Python, PyTorch, timm, segmentation_models_pytorch, Hugging Face Transformers, Albumentations, OpenCV, scikit-learn, pandas, matplotlib, seaborn. Trained on Google Colab GPUs.

## Notes

The slide data and model checkpoints are not included because of their size, and notebook outputs have been cleared to keep the file small. Paths point to the team's Google Drive and need updating to run elsewhere.
