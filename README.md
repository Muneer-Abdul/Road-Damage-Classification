# Road Damage Classification Using MobileNetV2

## Project Description

This project uses **Deep Learning and Transfer Learning** to classify road damage into two categories:

- **Pothole**
- **Road Crack**

The model is developed using TensorFlow and Keras in Google Colab. It uses the pre-trained MobileNetV2 model to identify road damage from images and predict the class with a confidence score.

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib
- MobileNetV2

## Dataset

The dataset contains two image categories:

1. `pothole` – Images of potholes.
2. `road crack` – Images of road cracks.

The dataset is uploaded as a ZIP file and extracted in Google Colab.

## Model Development

The project follows these steps:

1. Import the required Python libraries.
2. Upload and extract the image dataset.
3. Resize images to 224 × 224 pixels.
4. Split the dataset into 80% training and 20% validation.
5. Load the pre-trained MobileNetV2 model.
6. Freeze the pre-trained model layers.
7. Build and compile the classification model.
8. Train the model for 10 epochs.
9. Evaluate training and validation accuracy.
10. Test new images and display the predicted class and confidence score.

## Model Architecture

The model uses:

- MobileNetV2 for feature extraction.
- Global Average Pooling for feature reduction.
- Dropout (0.2) to help reduce overfitting.
- Softmax output layer for classification.

## How to Run

1. Open the notebook in Google Colab.
2. Upload the road damage dataset as a ZIP file.
3. Run the notebook cells in order.
4. Train the model.
5. Upload a new road image to test the prediction.

## Project Objective

The objective is to demonstrate how Artificial Intelligence and Deep Learning can be used for image classification and automated road damage identification.

## Author

**Abdul Muneer**

Bachelor of Information Technology  
University of Fiji

## Project Type

Academic Project – ITC 245: Artificial Intelligence Techniques
