# CCRCC RCCAID/RCCAIP Code Notebooks

This repository contains reproducible notebooks for the manuscript on deep learning-based grading and progression prediction of clear cell renal cell carcinoma (CCRCC).

## Notebooks

1. `01_prepare_patch_dataset.ipynb`  
   Prepare patch-level datasets from already extracted patches or from WSI + ASAP XML annotations.

2. `02_train_RCCAID_patch_classifier.ipynb`  
   Train patch-level RCCAID grading models with Xception, ResNet50, or InceptionV3.

3. `03_evaluate_RCCAID_and_wsi_map.ipynb`  
   Evaluate RCCAID models, calculate AUC/ACC/sensitivity/F1, quantify slide-level grade proportions, and generate panoramic grade maps.

4. `04_train_RCCAIP_progression_model.ipynb`  
   Train the RCCAIP progression prediction model using RCCAID grade proportions and clinicopathological features.

## Data availability

Raw WSI images and clinical tables are not included because they may contain private clinical information and are subject to institutional ethics and data-sharing restrictions. The expected data schemas and folder structures are documented in the notebooks.

## Suggested folder structure

```text
CCRCC-RCCAID-RCCAIP/
  notebooks/
    01_prepare_patch_dataset.ipynb
    02_train_RCCAID_patch_classifier.ipynb
    03_evaluate_RCCAID_and_wsi_map.ipynb
    04_train_RCCAIP_progression_model.ipynb
  data/
    raw_patches/
    processed/
    rccaip/
  models/
  outputs/
  requirements.txt
```

## Citation

Please cite the related manuscript when using this code.
