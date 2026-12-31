# TensorFlow Demo — CNN on MNIST

A Python notebook demonstrating training and testing a convolutional neural network (CNN) on the MNIST handwritten-digit dataset, with two hidden layers. I wrote it while learning TensorFlow, to see the full loop of loading data, building a model, training it, and checking how it does on digits it has not seen.

## What the notebook does

- Loads the MNIST dataset of handwritten digits.
- Builds a CNN with two hidden layers for classifying each digit image.
- Trains the model on the training split.
- Evaluates it on the test split so the accuracy reflects unseen data.

Everything is in the single notebook, `tf_demo.ipynb`, with the steps laid out cell by cell.

## Tech stack

- Python
- TensorFlow
- Jupyter notebook

## Running it

```bash
git clone https://github.com/shubhamprateek/tf_demo.git
cd tf_demo
pip install tensorflow jupyter
jupyter notebook tf_demo.ipynb
```

Then run the cells in order. The notebook downloads MNIST itself, so you will need an internet connection the first time. It also opens fine in Google Colab if you would rather not install TensorFlow locally.

## Project structure

```text
tf_demo.ipynb   The notebook: data, model, training, evaluation
README.md       This file
```
