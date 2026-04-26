# What Is a Neural Network?

A **neural network** is a computational model loosely inspired by the structure of the human brain. It's the foundation of modern machine learning.

## Basic Structure

A neural network consists of layers of **nodes** (neurons):

- **Input layer**: Receives raw data (e.g., pixel values of an image).
- **Hidden layers**: Transform the data through learned weights and activation functions.
- **Output layer**: Produces the final result (e.g., "cat" or "dog").

## How It Learns

During **training**, the network makes predictions and compares them to correct answers. The difference is called the **loss**. Using an algorithm called **backpropagation**, the network adjusts its internal weights to reduce the loss — repeating this over millions of examples.

## Why It Works

Neural networks are **universal function approximators** — given enough neurons and data, they can learn to approximate almost any function.

## Types of Neural Networks

| Type | Common Use |
|---|---|
| CNN (Convolutional) | Image recognition |
| RNN (Recurrent) | Text, time series |
| Transformer | Language models (GPT, BERT) |
| GAN | Image generation |

## Further Reading

- [Neural network — Wikipedia](https://en.wikipedia.org/wiki/Neural_network_(machine_learning))
