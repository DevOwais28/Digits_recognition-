# 🧠 MNIST Digit Recognition

A simple **handwritten digit recognition system** built using **TensorFlow** and **Keras**. The model is trained on the **MNIST dataset** and can predict digits (0–9) from 28x28 grayscale images.  

## 🧰 Tech Stack

- **Python**  
- **TensorFlow & Keras**  
- **NumPy**  
- **Matplotlib**  


## 📦 Dataset

- **MNIST (Modified National Institute of Standards and Technology)**  
- 70,000 handwritten digit images (28x28 pixels)  
  - 60,000 for training  
  - 10,000 for testing  

## 🏗 Architecture

- **Dense Neural Network**  
  - Input layer: Flatten (28x28 → 784)  
  - Hidden layer: Dense (128 neurons, ReLU activation)  
  - Output layer: Dense (10 neurons, Softmax activation)  

> Optional improvement: Use **CNN** for better feature extraction and accuracy.  


## ⚙ Features

- Data normalization (0–1 pixel scaling)  
- Model training with **sparse categorical crossentropy**  
- Accuracy evaluation on test dataset  
- Softmax probabilities for prediction confidence  
- Predicts external handwritten digit images  


## 🚀 How to Run

1. **Clone the repository**  
```bash
git clone <repo_url>
cd mnist-digit-recognition
