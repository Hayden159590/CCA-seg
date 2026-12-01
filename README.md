# CNN Segmentation and Connected Components Analysis

This repository contains a Jupyter Notebook that demonstrates **image segmentation using Convolutional Neural Networks (CNNs)** and **connected components analysis** to extract and analyze significant regions in segmented images. The notebook explores preprocessing steps, model design, evaluation, and visualization of segmentation results.

## Features

- **Image Segmentation**: Utilizes a CNN model for precise segmentation of input images.
- **Connected Components Analysis**: Identifies and labels individual connected regions in the segmented images for further analysis.
- **Preprocessing Pipeline**:
  - Image resizing and normalization.
  - Data augmentation for better generalization.
- **Postprocessing Techniques**:
  - Refines segmentation masks using connected components analysis.
- **Evaluation Metrics**:
  - Dice coefficient and Intersection over Union (IoU) for model performance measurement.
- **Visualization**:
  - Displays raw input images, ground truth masks, predicted segmentations, and labeled connected components.

## Requirements

To run the notebook, ensure you have the following dependencies installed:

- `numpy`
- `pandas`
- `matplotlib`
- `tensorflow`
- `scikit-learn`
- `opencv-python`
- `scipy`

Install these dependencies using:

```bash
pip install -r requirements.txt

## Notes

Connected component analysis is applied after CNN prediction to refine masks.

## License

Research and educational use.

