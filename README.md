# CNN Training and Model Interpretability

CNN classification and visual interpretation of pretrained ResNet models using PyTorch.

**Author:** Shideh Maleki · Graduate Deep Learning coursework

## What I worked on

- Trained a convolutional network on MNIST.
- Used Ignite for training, evaluation, early stopping, checkpoints and confusion matrices.
- Explored learned kernels, feature maps and occlusion-based interpretation with ResNet50.

## Getting started

Create a Python environment, install the dependencies with `pip install -r requirements.txt`, and open `cnn_interpretability.ipynb` in Jupyter or Colab. Run cells in order. A GPU is recommended for training. MNIST downloads through torchvision. For the interpretation section, provide a suitable image named `a-cat-and-a-dog.png` (or change the path). The notebook retrieves ImageNet class names from a linked public repository.

## Example output

![MNIST training visualization](results/mnist_training.png)

This repository documents coursework and hands-on experiments, not a peer-reviewed result or a claim of a novel method.
