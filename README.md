# Fashion-MNIST CNN Image Classifier

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

A computer-vision portfolio project that trains and evaluates a convolutional neural network to classify grayscale fashion-product images into 10 categories.

**Status:** Trained model, Jupyter notebook, and evaluation visualizations included.

## Results at a glance

| Recorded metric | Accuracy |
| :--- | ---: |
| Final training accuracy (epoch 6) | **92.80%** |
| Final validation accuracy (epoch 6) | **91.03%** |
| Held-out test accuracy | **90.49%** |

These metrics come from the stored notebook outputs for one six-epoch run, not a newly reproduced benchmark. Results may vary with environment and random initialization.

<div align="center">
  <img src="Results/accuracy.png" alt="Training and validation accuracy curves" width="48%"/>
  <img src="Results/loss.png" alt="Training and validation loss curves" width="48%"/>
</div>
<div align="center">
  <img src="Results/confusion_matrix.png" alt="Test-set confusion matrix" width="70%"/>
</div>

## What the project demonstrates

- Fashion-MNIST dataset loading and image normalization (28 × 28 grayscale).
- A CNN with two convolution/pooling stages, dense layers, and a 10-class softmax output.
- Adam optimization, sparse categorical cross-entropy, six epochs, batch size 64 and a 20% validation split.
- Test evaluation, confusion matrix, class predictions and error analysis.

## Explore the implementation

| Artifact | Purpose |
| :--- | :--- |
| [Training notebook](Notebooks/CNN_Image_Classification.ipynb) | Data loading, preprocessing, CNN training and evaluation |
| [Saved Keras model](Notebooks/Fashion_MNIST_CNN_Model.h5) | Model artifact from the existing run |
| [Sample predictions](Results/predictions.png) | Predicted and actual labels |
| [Error analysis](Results/errors.png) | Misclassified test examples |

## Reproduce locally

```bash
git clone https://github.com/sadihammad219-crypto/cnn-image-classifier.git
cd cnn-image-classifier
python -m venv .venv
source .venv/bin/activate
python -m pip install -r Requirements.txt
python -m pip install seaborn
python -m jupyter notebook Notebooks/CNN_Image_Classification.ipynb
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. The optional Keras architecture-plotting cell also requires pydot and a system Graphviz installation; skip it if unavailable. The notebook writes plots to a lowercase `results/` directory; on case-sensitive systems, create that directory at the repository root before running plot export cells. Existing recorded visualizations are in `Results/`.

The dataset is obtained through `tensorflow.keras.datasets.fashion_mnist.load_data()`. No real customer or retail data is required. Run the notebook cells in order to reproduce the experiment.

## Limitations

This is an educational image-classification experiment on Fashion-MNIST, not a production classifier. The stored test results describe this particular run; broader evaluation and deployment are not included.


---

**Hammad Sadi** · [GitHub portfolio](https://github.com/sadihammad219-crypto) · [LinkedIn](https://www.linkedin.com/in/hammad-sadi-7a44993ba/)
