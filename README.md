# Fashion MNIST Image Classification Using ANN

## Project Overview

This project implements a feedforward Artificial Neural Network (ANN) to classify fashion images using the Fashion MNIST dataset. It evaluates the impact of network architecture, optimizer selection, and data augmentation on image classification performance.

## Dataset

Fashion MNIST contains 70000 grayscale images across 10 fashion categories.

- Training images: 60000
- Testing images: 10000
- Image resolution: 28 * 28 pixels
- Number of classes: 10
- Dataset source: https://github.com/zalandoresearch/fashion-mnist

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Methodology

1. Load and visualize the Fashion MNIST dataset.
2. Normalize image pixel values to the range of 0–1.
3. Apply one-hot encoding to class labels.
4. Build and train a feedforward neural network.
5. Evaluate performance using accuracy, precision, recall, F1-score, classification report and confusion matrix.
6. Experiment with network architectures, optimizers and data augmentation.
7. Select the best model based on validation accuracy.

## Baseline Model Architecture

| Layer | Configuration |
|---|---|
| Input | 28 * 28 |
| Flatten | 784 features |
| Hidden Layer 1 | 128 neurons, ReLU |
| Hidden Layer 2 | 64 neurons, ReLU |
| Output | 10 neurons, Softmax |

### Training Configuration

- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Batch size: 32
- Epochs: 15
- Validation split: 20%

## Model Comparison

| Model | Training Accuracy | Validation Accuracy | Validation Loss |
|---|---:|---:|---:|
| Baseline ANN | 92.93% | 87.10% | 0.4467 |
| More Layers | 92.07% | 88.72% | 0.3507 |
| Larger Layers | 93.24% | 88.64% | 0.3971 |
| RMSprop Optimizer | 90.84% | 86.77% | 0.4839 |
| Data Augmentation | 81.42% | 84.38% | 0.4182 |

## Final Model Performance

The model with three hidden layers containing 128, 64, and 32 neurons achieved the highest final validation accuracy.

| Metric | Baseline Model | Best Model |
|---|---:|---:|
| Accuracy | 0.8618 | 0.8735 |
| Macro Precision | 0.8672 | 0.8747 |
| Macro Recall | 0.8618 | 0.8735 |
| Macro F1-score | 0.8620 | 0.8730 |

The selected model improved test accuracy by 1.17 percentage points compared with the baseline model.

## Practical Application

The trained model could be integrated into an online fashion retail platform to automatically categorize product images, reduce manual classification efforts and improve product catalog organization.

Production deployment would require additional testing for scalability, inference latency, system integration and reliability on real-world product images.

## Setup and Execution

1. Download the Jupyter Notebook from this repository.
2. Open Google Colab at https://colab.research.google.com/.
3. Upload the notebook.
4. Select Runtime -> Run all.
5. Review the model training results, evaluation metrics, and visualizations.

The Fashion MNIST dataset is automatically downloaded through TensorFlow/Keras. No manual dataset download is required.

## Conclusion

The experiments demonstrated that increasing network depth and layer sizes improved validation accuracy, while RMSprop and data augmentation reduced accuracy under the tested configurations.

The best-performing model achieved a test accuracy of 87.35%.

Future improvements could include dropout regularization, early stopping, hyperparameter tuning, and convolutional neural networks.
