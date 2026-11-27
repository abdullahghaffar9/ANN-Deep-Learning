# ANN and Deep Learning

A collection of hands-on laboratory notebooks covering foundational Python and NumPy concepts through classical neural-network models and convolutional neural networks.

This repository contains the completed practical work for **Artificial Neural Networks (AIC 380)**. The labs progress from Python fundamentals to implementing learning algorithms from scratch and building models with TensorFlow/Keras.

## What Has Been Completed

| Lab | Topic | Key Work |
|---|---|---|
| [Lab 01](Lab01_Basics_of_Python/) | Python basics | Data types, indexing, slicing, flow control, functions, lambdas, classes, inheritance, and file operations |
| [Lab 02](Lab02_Introduction_to_NumPy/) | NumPy | Arrays, indexing, matrix operations, broadcasting, linear algebra, reshaping, and random generation |
| [Lab 03](Lab03_Perceptron_Learning_Rule/) | Perceptron learning rule | Perceptron implemented with the delta rule; OR/XOR experiments, Iris classification, and misclassification analysis |
| [Lab 04](Lab04_Self_Organizing_Maps/) | Self-organizing maps | SOM architecture and online training, map visualization, cluster assignment, and real-world dataset evaluation |
| [Lab 05](Lab05_Learning_Vector_Quantization/) | Learning vector quantization | LVQ implemented from scratch and evaluated on the multiclass Iris dataset |
| [Lab 06](Lab06_Introduction_to_Keras_and_ANN/) | Keras and ANNs | MNIST feed-forward neural networks, architecture and optimizer experiments, wine-quality prediction, and regularization |
| [Lab 07](Lab07_Convolutional_Neural_Networks/) | Convolutional neural networks | CNN feature extraction and classification on MNIST, architectural experiments, optimizer comparisons, and performance plots |

## Technologies and Libraries

- Python 3
- Jupyter Notebook
- NumPy and Pandas
- Matplotlib and Seaborn
- scikit-learn
- TensorFlow and Keras

## Repository Structure

```text
Lab01_Basics_of_Python/
Lab02_Introduction_to_NumPy/
Lab03_Perceptron_Learning_Rule/
Lab04_Self_Organizing_Maps/
Lab05_Learning_Vector_Quantization/
Lab06_Introduction_to_Keras_and_ANN/
Lab07_Convolutional_Neural_Networks/
```

Each lab directory contains a Jupyter notebook. Lab 01 also includes example text, binary, and pickle data used in the exercises.

## Getting Started

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/abdullahghaffar9/ANN-Deep-Learning.git
cd ANN-Deep-Learning

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn tensorflow
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

Start Jupyter and open the notebook for the desired lab:

```bash
jupyter notebook
```

## Learning Outcomes

- Write and debug Python programs for numerical computing
- Manipulate and visualize data with NumPy and Matplotlib
- Understand perceptrons, competitive learning, and prototype-based classifiers
- Implement neural-network concepts from scratch
- Build, train, tune, and evaluate models with TensorFlow/Keras
- Compare architectures and optimizers using classification metrics and plots