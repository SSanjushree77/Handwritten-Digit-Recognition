
# Handwritten Digit Recognition with a Neural Network

## Project Overview

This project was developed as Task 3 of the VirtualWorks AI & Machine Learning Internship. It implements and compares a Dense Neural Network and a Convolutional Neural Network (CNN) for handwritten digit recognition using the MNIST dataset.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Pillow
- Google Colab

## Dataset

The MNIST dataset contains:

- 60,000 training images
- 10,000 testing images
- 28 × 28 grayscale images
- 10 digit classes (0–9)

Pixel values were normalized to the range of 0 to 1 before training.

## Model Architectures

### Dense Neural Network

- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Output layer with 10 neurons and Softmax activation
- 5 training epochs
- 10% validation split

### Convolutional Neural Network (CNN)

- Two Conv2D layers
- Two MaxPooling2D layers
- Flatten layer
- Dense layer with 128 neurons
- Softmax output layer
- 5 training epochs

## Model Performance

| Metric | Dense Neural Network | CNN |
|---|---:|---:|
| Training Accuracy | 98.69% | 99.53% |
| Validation Accuracy | 97.53% | 98.62% |
| Test Accuracy | 97.27% | 98.79% |
| Test Loss | 0.0888 | 0.0424 |
| Misclassified Images | 273 | 121 |

The CNN improved test accuracy by 1.52 percentage points and correctly classified 152 additional test images.

## Training and Evaluation

### Dense Neural Network Performance

![Dense Model Performance](dense_model_performance.png)

### CNN Training Curves

![CNN Training Curves](cnn_training_curves.png)

## Misclassification Analysis

The CNN misclassified 121 out of 10,000 test images. Five incorrect predictions were examined to understand the challenges associated with variations in handwriting, digit orientation, and similar digit shapes.

![Misclassified Digits](misclassified_digits.png)

## Additional Unseen Digit Testing

The trained CNN was evaluated on 30 additional handwritten-style digit images provided by VirtualWorks.

- Total images: 30
- Correct predictions: 30
- Incorrect predictions: 0
- Accuracy: 100%

Although the model successfully classified all supplied images, the small dataset size limits broader conclusions about generalization.

![Additional Digit Predictions](additional_digit_predictions.png)

## How to Run

1. Download the Handwritten_Digit_Recognition.ipynb notebook.
2. Open the notebook in Google Colab.
3. Select a CPU or GPU runtime.
4. Run the cells sequentially.
5. For additional digit testing, upload the 30 PNG images supplied in the original VirtualWorks my_digits folder.

## Conclusion

The CNN achieved better classification performance than the Dense Neural Network by learning spatial features such as edges, curves, and digit shapes.

Future improvements could include data augmentation, dropout, regularization, and early stopping.

## Author

S. Sanju Shree

B.E. Computer Science and Engineering (Artificial Intelligence)

Sathyabama Institute of Science and Technology

VirtualWorks AI & Machine Learning Internship — Task 3
