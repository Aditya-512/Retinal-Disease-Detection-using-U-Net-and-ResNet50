## AI-Assisted Optical Diagnostics for Eye and Retinal Diseases

## Overview
This project presents a complete deep learning pipeline for automated retinal disease diagnosis using fundus images. It integrates vessel segmentation, feature extraction, and disease classification to assist in identifying conditions such as diabetic retinopathy, glaucoma, and age-related macular degeneration.

## Dataset
The system utilizes the DRIVE dataset for vessel segmentation and the EyePACS dataset for disease classification. Images are preprocessed by resizing and normalization to ensure consistency across the pipeline.

## Methodology
The pipeline is divided into three major components:

1. Vessel Segmentation
   A U-Net architecture is used to perform pixel-wise segmentation of retinal blood vessels. The model captures both contextual and spatial information using an encoder–decoder structure with skip connections.

2. Feature Extraction
   From the segmented vessel masks, key medical features are extracted, including:

* Vessel Density
* Vessel Tortuosity
* Branching Complexity

These features provide clinically relevant information about retinal health.

3. Disease Classification
   A deep convolutional neural network based on ResNet50 is used for classification. Two models are implemented:

* A baseline model using only image data
* An advanced model combining image features with extracted vessel features

## Training and Evaluation
The models are trained using standard techniques such as train-validation split, adaptive optimization (Adam), and early stopping. Performance is evaluated using classification metrics including accuracy, precision, recall, and F1-score.

## Pipeline Workflow
Input Retinal Image
→ Vessel Segmentation (U-Net)
→ Feature Extraction
→ Disease Classification (ResNet50)
→ Diagnostic Output

## Output
The system generates:

* Predicted disease class
* Confidence score
* Vessel-based feature analysis
* Visualization of segmentation and classification results

## Applications
This project demonstrates the potential of AI in medical imaging for:

* Early detection of retinal diseases
* Clinical decision support
* Automated screening systems

## Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy, Pandas, Matplotlib

## Conclusion
This project showcases a hybrid approach combining deep learning and domain-specific feature engineering to improve diagnostic accuracy in retinal disease detection.
