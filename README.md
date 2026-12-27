
# Deep Learning Practice 🧠

A collection of code, experiments, and Jupyter notebooks documenting my journey learning Deep Learning—covering everything from foundational neural networks and optimization techniques to Convolutional Neural Networks (CNNs).

---

## 📂 Repository Contents

### Foundations & Regularization
- **[Perceptron trick.ipynb](Perceptron%20trick.ipynb)** — Implementation of the basic perceptron learning algorithm.
- **[backpropagation_regression.ipynb](backpropagation_regression.ipynb)** — Backpropagation implemented for a regression task.
- **[Customer Churn Prediction Using ANN.ipynb](Customer%20Churn%20Prediction%20Using%20ANN.ipynb)** — Artificial Neural Network (ANN) for binary classification on customer churn data.
- **[algorithms_ml_modelling.ipynb](algorithms_ml_modelling.ipynb)** — Exploring and comparing core ML/DL modeling algorithms.
- **[Early_Stopping.ipynb](Early_Stopping.ipynb)** — Preventing overfitting using early stopping callbacks.
- **[Regularization_in_keras.ipynb](Regularization_in_keras.ipynb)** — Applying regularization techniques in Keras to improve generalization.

### Convolutional Neural Networks (CNNs)
- **[cnn_padding_demo_.ipynb](cnn_padding_demo_.ipynb)** — Demonstration of padding mechanics in convolutional layers.
- **[LENET_architecture.ipynb](LENET_architecture.ipynb)** — Implementation of the classic LeNet architecture using PyTorch.
- **[cats_Vs_dogs_classification.ipynb](cats_Vs_dogs_classification.ipynb)** — *Latest Addition!* Dog vs. Cat image classification using a 2D CNN.
- - **`simplecnn_cifar10_(1).ipynb`** — Custom 3-block PyTorch CNN trained on CIFAR-10 (auto-downloaded via `torchvision`) with data augmentation, BatchNorm, and Dropout, reaching **80.19% validation accuracy** in 10 epochs.

---

## 🚀 Latest Highlight: Dog vs. Cat Image Classification (2D CNN)

Implemented an end-to-end image classification pipeline in [`cats_Vs_dogs_classification.ipynb`](cats_Vs_dogs_classification.ipynb) using **TensorFlow** and **Keras**.

**Key Features:**
- **Data Pipeline:** Dataset loading and preprocessing for binary image classification.
- **CNN Architecture:** Custom 2D Convolutional Neural Network built with `Conv2D`, `MaxPooling2D`, `Flatten`, and `Dense` layers.
- **Training & Monitoring:** Model training with accuracy and loss curve visualizations.
- **Evaluation & Inference:** Performance evaluation using a confusion matrix, classification report, and single-image prediction functionality.

---

## 🛠️ Tech Stack
- **Languages:** Python
- **Frameworks:** TensorFlow, Keras, PyTorch
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries:** NumPy, Matplotlib, Scikit-learn (for metrics & evaluation)
