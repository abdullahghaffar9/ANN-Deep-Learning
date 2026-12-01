# Artificial Neural Networks and Deep Learning

Lab work for **Artificial Neural Networks (AIC 380)** at COMSATS University Islamabad. The labs go from Python and NumPy foundations to classical neural models written from scratch (perceptron, self-organising map, learning vector quantization) and then to fully connected and convolutional networks in TensorFlow/Keras.

Every notebook is saved with its outputs, so results and plots are visible on GitHub without running anything.

## Results at a glance

| Lab | Model | Data | Result |
|---|---|---|---|
| 03 | Perceptron, delta rule, **from scratch** | OR and XOR gates | Learns OR; fails on XOR, as expected for a linear model |
| 03 | Perceptron, **from scratch** | Breast Cancer Wisconsin, one feature pair, 25% test split | 83.92% test accuracy |
| 04 | Self-organising map, **from scratch** | Iris (150 samples), UCI Wine | Classes form separate regions on the map (visual evaluation) |
| 05 | Learning vector quantization (LVQ1), **from scratch** | Iris, 30% test split (45 samples) | 84.44% test accuracy; setosa perfect, versicolor/virginica confused |
| 06 | Fully connected network, Keras | MNIST subset (10,000 train / 2,000 test) | 91.85% baseline |
| 06 | Same, wider layers 256-128 | MNIST subset | 92.50% |
| 06 | Same, sigmoid activations | MNIST subset | 86.70% |
| 06 | Same, SGD optimiser | MNIST subset | 79.20% |
| 06 | Fully connected network | UCI Wine, 3 cultivars (178 samples) | 100% before, 97.78% after adding L2 and dropout |
| 07 | CNN, Keras | MNIST subset (12,000 train / 2,000 test) | 97.05% |
| 07 | Deeper CNN with batch normalisation and dropout | MNIST subset | 97.65% |

Notes on reading these numbers:

- The MNIST models are trained on subsets and for only a few epochs to keep run times short, so they sit below full-dataset results.
- The Wine dataset in Lab 06 is the small three-class cultivar dataset from scikit-learn, not the larger wine-quality dataset. With 45 test samples, 100% accuracy is plausible but a single misclassified sample changes the score by about 2 points.

## Labs

| Lab | Topic | What is in it |
|---|---|---|
| [01](Lab01_Basics_of_Python/) | Python basics | Data types, slicing, control flow, functions, classes and inheritance, file I/O and pickle |
| [02](Lab02_Introduction_to_NumPy/) | NumPy | Matrix creation and indexing, reshaping, linear algebra, random generation, a grades analysis task |
| [03](Lab03_Perceptron_Learning_Rule/) | Perceptron | A reusable `Perceptron` class trained with the delta rule; OR/XOR, Iris, decision boundaries and learning curves |
| [04](Lab04_Self_Organizing_Maps/) | Self-organising maps | SOM with online training, neighbourhood decay, map visualisation and best-matching-unit cluster assignment |
| [05](Lab05_Learning_Vector_Quantization/) | Learning vector quantization | LVQ prototypes and update rule, a synthetic binary example, multiclass Iris with a classification report |
| [06](Lab06_Introduction_to_Keras_and_ANN/) | Keras and ANNs | MNIST baseline and controlled experiments on width, activation and optimiser; Wine classification with L2 and dropout |
| [07](Lab07_Convolutional_Neural_Networks/) | CNNs | Convolutional feature extractor and classifier on MNIST, experiments with kernel size (3x3 vs 5x5) and filter count (32 vs 64), a deeper model with batch normalisation and dropout, training curves and a confusion matrix |

## What I took away

- **Why depth matters, concretely.** The from-scratch perceptron solves OR and fails on XOR, which is the reason multi-layer networks exist.
- **Controlled experiments.** Lab 06 changes one thing at a time from the same baseline. The optimiser had the largest effect (plain SGD lost about 12 points in the same few epochs) and the activation function the next largest.
- **Regularisation is not free.** On a small, easy dataset, L2 and dropout lowered test accuracy slightly (100% to 97.78%); its value shows on larger, noisier problems.

## Running the notebooks

```bash
git clone https://github.com/abdullahghaffar9/ANN-Deep-Learning.git
cd ANN-Deep-Learning
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter numpy pandas matplotlib seaborn scikit-learn tensorflow
jupyter notebook
```

All datasets are loaded from scikit-learn or Keras inside the notebooks; nothing needs to be downloaded by hand.

## Repository structure

```text
Lab01_Basics_of_Python/                 notebook plus small text, binary and pickle files it creates and reads
Lab02_Introduction_to_NumPy/
Lab03_Perceptron_Learning_Rule/
Lab04_Self_Organizing_Maps/
Lab05_Learning_Vector_Quantization/
Lab06_Introduction_to_Keras_and_ANN/
Lab07_Convolutional_Neural_Networks/
```
