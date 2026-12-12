
# Automated 3D Brain Tumor Segmentation using Attention U-Net with Multi-Task Regularization

## Overview

This project presents a deep learning-based approach for automated **3D glioma segmentation** using multiparametric MRI scans. It employs a 3D Attention U-Net with attention-gated skip connections and auxiliary classification-based multi-task regularization to improve feature learning and segmentation of heterogeneous brain tumor regions.

The model was evaluated on 251 unseen patients from the **BraTS 2023 dataset**.

## Key Features

- **3D Attention U-Net:** Performs volumetric brain tumor segmentation.
- **Attention-Gated Skip Connections:** Focus on relevant tumor features while suppressing irrelevant background information.
- **Multi-Task Regularization:** Uses auxiliary classification to improve contextual feature learning.
- **Multi-Region Segmentation:** Identifies Whole Tumor (WT), Tumor Core (TC), and Enhancing Tumor (ET).
- **Patient-Level Evaluation:** Tested on 251 unseen patients.

## Model Architecture

The proposed architecture combines a 3D U-Net encoder-decoder structure with attention mechanisms and auxiliary supervision.

1. **Input:** Multiparametric MRI volumes.
2. **Encoder:** Extracts hierarchical spatial and volumetric features.
3. **Attention Gates:** Refine skip-connection features to emphasize relevant tumor regions.
4. **Decoder:** Reconstructs spatial details and generates segmentation masks.
5. **Auxiliary Classification:** Provides additional supervision through multi-task regularization.

## Dataset

The model was evaluated using the **BraTS 2023 (Brain Tumor Segmentation) dataset**, containing multiparametric MRI scans.

The segmentation targets include:

- Whole Tumor (WT)
- Tumor Core (TC)
- Enhancing Tumor (ET)

## Performance Results

Evaluated on a held-out test set of **251 unseen patients**.

| Tumor Region | Dice Similarity Coefficient |
|---|---:|
| Whole Tumor (WT) | **0.927** |
| Tumor Core (TC) | **0.877** |
| Enhancing Tumor (ET) | **0.831** |

## Output Visualizations

### 1. MRI Input and Tumor Segmentation

<!-- Add your segmentation output image here -->

![MRI Input and Segmentation](images/segmentation_output.png)

### 2. Ground Truth vs Predicted Segmentation

<!-- Add comparison images here -->

![Ground Truth vs Prediction](images/ground_truth_comparison.png)

### 3. Additional Prediction Results

<!-- Add more output images here -->

![Additional Results](images/additional_results.png)

## Technologies Used

- Python
- PyTorch
- Deep Learning
- 3D Attention U-Net
- Multi-Task Learning
- Medical Image Processing
- Multiparametric MRI
- BraTS 2023 Dataset

## Applications

- Automated brain tumor segmentation.
- Visualization of glioma sub-regions.
- Medical image analysis and research.
- Potential support for clinical assessment and treatment planning.

## Conclusion

This project demonstrates an attention-guided 3D segmentation approach enhanced by auxiliary multi-task supervision. Evaluation on 251 unseen patients achieved Dice scores of **0.927 for WT, 0.877 for TC, and 0.831 for ET**.

**Note:** This project is intended for research and educational purposes and is not a substitute for professional medical diagnosis.

---

**Project Focus:** Deep Learning | Medical Image Analysis | 3D Image Segmentation | Attention Mechanisms | Multi-Task Learning
