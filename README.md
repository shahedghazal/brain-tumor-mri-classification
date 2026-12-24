# Brain Tumor Classification from MRI Images

Classifies brain MRI scans into four classes: glioma, meningioma, pituitary tumor and no tumor.

## Highlights
- Custom multi-scale CNN (parallel 3x3, 5x5 and 7x7 convolutions)
- Comparison with transfer learning models and a Vision Transformer
- Grad-CAM heatmaps and a Gradio demo interface

## Data
2,870 images from a public Kaggle brain tumor MRI dataset (80% training, 20% validation).
Preprocessing: grayscale, resize to 256x256, Gaussian blur, SMOTE on the training set.

## Results (validation set, 574 images, 3 epochs)
| Model | Accuracy |
|---|---|
| Custom multi-scale CNN | 89% |
| ResNet50 | 85% |
| MobileNetV2 | 81% |
| EfficientNetB0 | 80% |
| VGG16 | 79% |
| Xception | 76% |
| AlexNet | 68% |
| InceptionV3 | 62% |
| Vision Transformer | 57% |
| DenseNet121 | 31% |

## How to run
Open `brain_tumor_classification.ipynb` in Google Colab with a GPU, add the dataset to your Google Drive, and update the dataset path.

## Known issues
- The Gradio demo scales pixels differently from training, so its predictions may be unreliable.
- The second binary VGG16 experiment has misaligned labels, so its results are not valid.

## Team
Shahed Ghazal, Rama Zurik and Noor Azzam, Abu Dhabi University (course AIRE410).
