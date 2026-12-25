# Plant disease detection with a CNN

A TensorFlow/Keras notebook that trains a convolutional neural network to find plant diseases from leaf photos.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nhathoangbui123/plant-disease-cnn/blob/main/Plant_Disease_CNN.ipynb)

## What the notebook does

1. Downloads the [New Plant Diseases Dataset](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) from Kaggle
2. Prepares and augments the images (128 x 128)
3. Trains the CNN
4. Plots accuracy and loss, and prints a classification report
5. Predicts the disease for a photo you upload

## Run it

1. Open the notebook in Colab with the button above.
2. Create an API token in your Kaggle account settings and upload `kaggle.json` to Colab.
3. Run all cells. A GPU runtime is recommended.

## License

See [LICENSE](LICENSE).
