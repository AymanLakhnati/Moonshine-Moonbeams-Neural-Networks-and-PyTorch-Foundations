# Moonshine Moonbeams: Neural Networks and PyTorch Foundations

This project is a beginner-friendly machine learning project focused on understanding neural networks from the ground up. It combines a manual neural network implementation with PyTorch practice to show how deep learning works internally and how PyTorch simplifies the process.

## Project Overview

The project explores the core concepts behind neural networks, including tensor operations, automatic differentiation, gradient accumulation, model training, and binary classification using a non-linear dataset.

The main dataset used is the `make_moons` dataset from scikit-learn, which is useful for testing neural networks on a simple but non-linear classification problem.

## What This Project Covers

### 1. Neural Network from Scratch

A neural network was implemented manually using NumPy. This includes:

* Parameter initialization
* Forward propagation
* ReLU and sigmoid activation functions
* Binary cross-entropy loss
* Backpropagation
* Gradient descent parameter updates
* Training loss tracking
* Test accuracy evaluation

### 2. PyTorch Neural Network

The same type of classification problem was also implemented using PyTorch. This version includes:

* Defining a neural network architecture with `torch.nn`
* Using activation functions
* Defining a binary cross-entropy loss function
* Using the Adam optimizer
* Writing a full training loop
* Evaluating the model on a test set
* Plotting the training loss curve

### 3. PyTorch Tensor Practice

The project also includes basic PyTorch tensor operations, such as:

* Creating tensors
* Checking tensor shapes
* Reshaping tensors
* Converting between NumPy arrays and PyTorch tensors
* Performing basic tensor operations
* Checking tensor data types

### 4. Autograd Practice

This project demonstrates how PyTorch automatically calculates gradients using autograd. It includes examples of:

* Computing gradients for simple functions
* Understanding `requires_grad=True`
* Calling `.backward()`
* Reading gradients using `.grad`
* Manually verifying PyTorch gradients

### 5. Gradient Accumulation

The project also demonstrates a common PyTorch mistake: gradients accumulate by default unless they are reset. It shows the difference between running `.backward()` repeatedly with and without clearing gradients.

## Technologies Used

* Python
* NumPy
* PyTorch
* scikit-learn
* Matplotlib
* Jupyter Notebook

## Project Files

* `neuralnt.ipynb` — main notebook containing the neural network, PyTorch practice, autograd examples, and training experiments
* `requirements.txt` — Python dependencies required to run the project
* `training_loss.png` — loss curve for the neural network from scratch
* `pytorch_training_loss.png` — loss curve for the PyTorch neural network
* `README.md` — project documentation

## Results

The neural network was trained on the `make_moons` dataset and evaluated using test accuracy. The project helped show the difference between implementing neural networks manually and using PyTorch's built-in autograd and optimization tools.

The NumPy version makes the internal mathematics clearer, while the PyTorch version makes the workflow shorter, cleaner, and more scalable.

## Key Learning Outcomes

Through this project, I practiced:

* How neural networks process inputs through layers
* How loss functions measure prediction error
* How backpropagation calculates gradients
* How optimizers update model parameters
* How PyTorch handles automatic differentiation
* Why gradients must be reset during training
* How to structure and document a machine learning project

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/AymanLakhnati/Moonshine-Moonbeams-A-Neural-Network-from-Scratch.git
```

Navigate into the project folder:

```bash
cd Moonshine-Moonbeams-A-Neural-Network-from-Scratch
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook neuralnt.ipynb
```

## Future Improvements

Possible improvements for this project include:

* Adding decision boundary visualization
* Comparing different optimizers such as SGD and Adam
* Testing different network architectures
* Adding more evaluation metrics
* Turning the notebook into a clean Python script
* Adding a short project report explaining the math behind backpropagation

## Author

Created by Ayman Lakhnati as part of my AI and machine learning learning journey.
