# PyTorch-MNIST-Classifier

A simple neural network built with PyTorch to classify handwritten digits from the MNIST dataset.

---

## What the model does

- Loads the MNIST dataset of 28x28 grayscale images (digits 0–9)
- Defines a fully connected neural network using `torch.nn`
- Trains the model using Adam optimizer and CrossEntropy loss
- Evaluates performance after each epoch
- Visualizes accuracy, loss, and confusion matrix

---

## Model Architecture

- Input Layer: 784 neurons (28x28 pixels flattened)
- Hidden Layer 1: 128 neurons + ReLU
- Hidden Layer 2: 64 neurons + ReLU
- Output Layer: 10 neurons (for digits 0–9)
- Visualizes accuracy, loss, and confusion matrix

---

## How to run the project

1. Clone the repository:
   ```bash
   git clone https://github.com/SobhanEyvazipourKDZ/PyTorch-MNIST-Classifier
   cd PyTorch-MNIST-Classifier
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the training script:
   ```bash
   python train.py
   ```

4. (Optional) To see a sample image from the dataset:
   ```bash
   python datavisualised.py
   ```

---

## Results

After 5 epochs, the model reaches approximately 97% accuracy on the test dataset.

### Loss and Accuracy per Epoch

![Loss and Accuracy](loss_accuracy.png)

### Confusion Matrix

The matrix below shows the number of correct and incorrect predictions for each digit:

![Confusion Matrix](confusion_matrix.png)

---

## Notes from the author

I focused on learning the core concepts:

- What happens in each part of the training loop
- How tensors flow through layers
- How backpropagation works under the hood
- How to interpret model performance, not just print accuracy

---

## Technologies used

- Python
- PyTorch
- torchvision
- matplotlib
- seaborn
- scikit-learn

## Author

**Sobhan Eyvazipour**

- GitHub: [SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
