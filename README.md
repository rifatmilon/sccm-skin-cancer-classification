# SCCM: Interpretable Enhanced VGG16-Based Skin Cancer Classification

SCCM (Skin Cancer Classification Model) is an interpretable, enhanced transfer-learning model built on **VGG16** for **binary skin cancer classification (benign vs malignant)** using dermoscopic images. The model combines a fine-tuned convolutional backbone with a compact custom classifier head, multiple regularization techniques, and **Augmented Grad-CAM++** for clinically meaningful explanations. It is integrated into a desktop application that supports offline, real-time screening.

The work has been peer-reviewed and published as:

> Aknda, M.R.; Farid, F.A.; Uddin, J.; Mansor, S.; Kibria, M.G.  
> **SCCM: An Interpretable Enhanced Transfer Learning Model for Improved Skin Cancer Classification.**  
> *BioMedInformatics* 2025, 5(3), 43.  
> DOI: [10.3390/biomedinformatics5030043](https://doi.org/10.3390/biomedinformatics5030043)

This repository serves as a **research and portfolio summary** of SCCM.  
⚠️ Training code, trained weights, and the desktop application are not shared publicly in this repository, but can be demonstrated privately.

---

## 1. Motivation

Skin cancer is the most common cancer worldwide, with melanoma and other malignant forms responsible for the majority of related deaths. Early, reliable detection is critical, yet:

- Visual inspection and biopsy are **subjective, slow, and costly**.  
- Existing deep learning methods often suffer from **overfitting, lack of interpretability, and limited deployability** in real-time clinical workflows.

SCCM is designed to address these issues by providing:

- A **compact, robust transfer learning model** with improved generalization.  
- **Explainable AI** through Grad-CAM++ visualizations.  
- A **deployable desktop application** for offline, real-time use.

---

## 2. Method Overview

SCCM follows a transfer-learning approach:

- Uses **VGG16 pre-trained on ImageNet** as the feature extractor.  
- Freezes all convolutional blocks **except the last one**, which is fine-tuned on dermoscopic images to adapt to the skin cancer domain.  
- Adds a custom dense classifier head with:
  - Flatten layer  
  - Dense layer (64 neurons, LeakyReLU)  
  - Dense layer (32 neurons, LeakyReLU)  
  - Output layer (1 neuron, sigmoid for benign vs malignant)

To improve stability and generalization, the classifier head uses:

- **Batch Normalization**  
- **L2 kernel regularization**  
- **Dropout** (0.4 and 0.3 on the dense layers)  
- **Class weighting** during training to mitigate dataset imbalance  

Augmented Grad-CAM++ is integrated on top of the trained model to generate robust heatmaps that highlight regions responsible for each prediction.

### 2.1. System Architecture Diagram / Workflow Overview

![System Architecture](figures/system_architecture.png)

---

## 3. Dataset

The model is trained and evaluated on the publicly available **“Skin Cancer – Malignant vs. Benign”** dataset from Kaggle, originally sourced from the ISIC archive.

- Total images: **3297** dermoscopic images  
  - Malignant: **1680**  
  - Benign: **1617**  
- Image type: dermoscopic RGB images  
- Input size (after preprocessing): **224 × 224 × 3**

### 3.1. Data Splits

For SCCM:

- **Training set:** 73% (2407 images)  
- **Validation set:** 7% (230 images)  
- **Test set:** 20% (660 images)

An additional **independent validation** was performed on the Kaggle dataset **“Skin Cancer ISIC 2019 & 2020 Malignant or Benign”** (1100 images; 550 benign, 550 malignant) to assess generalization.

---

## 4. Model Architecture

### 4.1. Backbone: VGG16

- Base model: **VGG16** pre-trained on ImageNet  
- Convolutional structure: 5 blocks with 3×3 convolutions and max-pooling  
- In SCCM:
  - Blocks **1–4 are frozen**  
  - Block **5 is unfrozen and fine-tuned** on dermoscopic images  

This preserves generic low- and mid-level visual features while adapting high-level representations to skin lesions.

### 4.2. Custom Classifier Head

After the final convolutional block, features are passed through:

- **Flatten** layer  
- **Dense (64)** + LeakyReLU  
  - L2 kernel regularization (λ = 0.002)  
  - Batch Normalization  
  - Dropout 0.4  
- **Dense (32)** + LeakyReLU  
  - L2 kernel regularization (λ = 0.002)  
  - Batch Normalization  
  - Dropout 0.3  
- **Dense (1)** + Sigmoid (benign vs malignant)

This design keeps the architecture **compact and computationally efficient**, while still achieving strong performance.

#### 4.3. Model Architecture Diagram

![Model Architecture](figures/model_architecture.webp)

---

## 5. Training Pipeline

Key steps in the training workflow:

### 5.1. Preprocessing

- Resize images to **224 × 224 × 3**  
- Normalize pixel values (scaling to [0, 1])

### 5.2. Transfer Learning Setup

- Load VGG16 with ImageNet weights  
- Freeze all layers except the last convolutional block  
- Attach the custom classifier head described above  

### 5.3. Optimization

- Optimizer: **Adam**  
- Loss: **Binary Cross-Entropy**  
- Initial learning rate: **0.001**, reduced to an optimal **5 × 10⁻⁵** after tuning  
- Batch size: **32** (selected after exploring 8–128)  
- Epochs: **10** (higher epochs did not improve performance and increased overfitting risk)

### 5.4. Regularization & Imbalance Handling

- L2 regularization in dense layers  
- Dropout in dense layers  
- Class weights computed from benign vs malignant counts to reduce imbalance bias  

### 5.5. Monitoring

- Training and validation **loss/accuracy** tracked per epoch  
- Final model selected based on **validation and test performance**

---

## 6. Explainability: Augmented Grad-CAM++

To improve interpretability and support clinical decision-making, SCCM integrates **Augmented Grad-CAM++** in the back-end:

- For each uploaded image, multiple **test-time augmentations** (flip, rotation, zoom, etc.) are generated.  
- Grad-CAM++ heatmaps are computed for each augmented image.  
- Heatmaps are **averaged** to produce a stable attention map with reduced noise.

The output is a heatmap overlay that:

- Highlights regions most influential in the malignant/benign decision.  
- Typically focuses on irregular borders and pigmentation patterns, aligning with dermatological criteria.

### 6.1. Grad-CAM++ Heatmap

![Grad-CAM++ Heatmap Analysis](figures/heatmap_analysis.png)
Heatmap Analysis: (a) Input Image. (b) Heatmap Overlay.

---

## 7. Desktop Application

SCCM is deployed as a **desktop application** that runs locally and can operate offline.

### 7.1. Technology Stack

- **Backend:** Python 3.10.11, Flask  
- **UI wrapper:** pywebview (desktop window around a web interface)  
- **Frontend:** HTML5, CSS3  
- **Packaging:** PyInstaller for generating a Windows executable (`.exe`)

### 7.2. Workflow

1. User launches the SCCM desktop app.  
2. Uploads a dermoscopic image.  
3. Backend preprocesses the image, runs SCCM, and generates:
   - Predicted class (benign / malignant)  
   - Confidence score  
   - Grad-CAM++ heatmap overlay  

4. The interface displays:
   - Original image  
   - Heatmap visualization  
   - Classification summary  

5. User can download a **PDF report** containing:
   - Prediction and confidence  
   - Image and heatmap  
   - Model metadata (e.g., version, timestamp)

### 7.3. Desktop Application Interface

![SCCM Desktop Application GUI](figures/desktop_app_gui.webp)
Graphical User Interface of Desktop Application: (a) Upload Image. (b) Preview of the Uploaded Image. (c) Classification Analysis with Heatmap Overlay. (d) Downloaded Report.

---

## 8. Results Summary

All results reported here follow the configuration described in the paper and use the same Kaggle dataset and splits.

### 8.1. Test Set (Kaggle “Skin Cancer – Malignant vs. Benign”)

- **Test accuracy:** 90.91%  
- **Test loss:** 0.3570  

Key confusion matrix insights (test set):

- Correct predictions:
  - Benign: 329 images  
  - Malignant: 271 images  
- Misclassifications:
  - Benign → Malignant: 31  
  - Malignant → Benign: 29  

Derived metrics:

- **Sensitivity (Recall):** 90.33%  
- **Specificity:** 91.39%  
- **Precision:** 89.74%  
- **F1-score:** 90.03%

#### Confusion Matrix – Test Set

![Confusion Matrix (Test Set)](figures/confusion_matrix.png)

### 8.2. External Validation (ISIC 2019–2020 Kaggle Set)

On the independent dataset **“Skin Cancer ISIC 2019 & 2020 Malignant or Benign”** (1100 images, balanced):

- **Accuracy:** 93.73%  
- **Validation loss:** 0.2348  

### 8.3. Comparison with Other Methods

When evaluated on the same Kaggle dataset and under consistent tuning, SCCM outperforms or matches several strong baselines, including:

- Modified VGG16 with data augmentation (89.09%)  
- Fine-tuned VGG16 with texture/shape features (84.24%)  
- CNN with transfer learning (86.65%)  
- InceptionNet-based model (85.94%)  
- Pre-trained deep networks (ResNet-18 best at 89.00%)  
- Histogram-based local descriptors + XGBoost (90.00%)

SCCM reaches **90.91% accuracy**, with consistently strong precision, recall, specificity, and F1-score, while remaining compact and interpretable.

---

## 9. Requirements

The SCCM implementation uses **Python** with deep learning, computer vision, and web libraries.  
Dependencies include:

- TensorFlow 2.19 / Keras  
- NumPy, Pandas  
- Matplotlib, Seaborn  
- scikit-learn  
- OpenCV  
- Flask  
- pywebview  
- PyInstaller  

> This repository does **not** include the actual training scripts, configuration files, or environment setup.  
> The list above is provided for **reference**, based on the stack used in the project.

---

## 10. Limitations and Future Work

As discussed in the paper:

- The model relies on **dermoscopic images**; performance on non-dermoscopic, low-quality, or non-standard images may be degraded.  
- Some misclassifications occur where benign lesions are predicted as malignant and vice versa; these require careful handling in clinical workflows.

Future directions include:

- Incorporating additional, higher-quality and more diverse datasets  
- Reducing misclassification rates through further architectural and data improvements  
- Integrating dermoscope-based IoT capture devices for more seamless clinical deployment  

---

## 11. Citation

If you reference this work, please cite:

> Aknda, M.R.; Farid, F.A.; Uddin, J.; Mansor, S.; Kibria, M.G.  
> **SCCM: An Interpretable Enhanced Transfer Learning Model for Improved Skin Cancer Classification.**  
> *BioMedInformatics* 2025, 5(3), 43.  
> DOI: [10.3390/biomedinformatics5030043](https://doi.org/10.3390/biomedinformatics5030043)

---

## 12. Author & Contact

**Md. Rifat Aknda**  
AI/ML Engineer • IoT & ML Developer  

GitHub: [rifatmilon](https://github.com/rifatmilon)  
LinkedIn: [Md. Rifat Aknda](https://www.linkedin.com/in/rifatmilon/)  

For collaboration, or deeper technical discussion, feel free to reach out.
