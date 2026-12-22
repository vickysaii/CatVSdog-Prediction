# Cat vs Dog Image Classifier

A model that looks at a photo and says whether it shows a cat or a dog.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vickysaii/CatVSdog-Prediction/blob/main/Cats_Vs_Dogs.ipynb)

## Data
`cats_vs_dogs` from TensorFlow Datasets (downloaded automatically). 80% is used for training and 20% for testing.

## How it works
- Images are resized to 128x128 and pixel values scaled to 0-1.
- A convolutional neural network (CNN, a model built for images) with three convolution layers (32, 64, 128 filters), then a dense layer with dropout.
- Trained for 5 rounds.

## Result
About **82% accuracy** on the test data. Training accuracy reached 88%, so the model is starting to memorise the training images.

## Run it
Open the Colab badge above and run all cells (a GPU runtime is much faster). To run locally:

```bash
pip install tensorflow tensorflow-datasets matplotlib seaborn scikit-learn notebook
jupyter notebook Cats_Vs_Dogs.ipynb
```

## Ideas to improve
Data augmentation (flipping and rotating images), or starting from a pre-trained model such as MobileNet.


## Author

Annarapu Virupaksh ([@vickysaii](https://github.com/vickysaii))
