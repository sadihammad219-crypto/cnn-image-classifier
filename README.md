# CNN Image Classification

This project implements an image classification model using a Convolutional Neural Network (CNN) with TensorFlow and Keras.

## Project Overview

The goal of this project is to build and train a CNN model for image classification.

The complete model development process includes:

* Dataset loading
* Data preprocessing
* Image normalization
* CNN model construction
* Model compilation
* Model training
* Model evaluation
* Accuracy and loss visualization
* Prediction on test images

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

## CNN Architecture

The CNN model consists of:

1. Input Layer
2. Convolutional Layer
3. Max Pooling Layer
4. Convolutional Layer
5. Max Pooling Layer
6. Flatten Layer
7. Dense Layer
8. Output Layer

## Project Structure

```text
CNN-Image-Classification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
   └── CNN_Image_Classification.ipynb

```

## Model Training

The model is trained using the training dataset and evaluated using validation/test data.

The training process uses:

* Optimizer: Adam
* Loss Function: sparse_categorical_crossentropy
* Evaluation Metric: Accuracy
* Epochs: 6

## Results

The model performance is evaluated using accuracy and loss curves.

Training Accuracy: 90.49%

Validation Accuracy: 90.83%
## How to Run

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Open the project folder:

```bash
cd CNN-Image-Classification
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook:

```text
notebooks/CNN_Image_Classification.ipynb
```

Run the notebook cells from top to bottom.

## Dataset

The dataset used in this project is Fashion Product Classification using Artificial Neural Network.

Dataset Source: tensorflow.keras.datasets.fashion_mnist.load_data()

## Author

Hammad Sadi

GitHub: https://github.com/sadihammad219-crypto/cnn-image-classifier.git
