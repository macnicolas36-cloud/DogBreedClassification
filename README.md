Dog Breed Classification
End-to-end multi-class image classification identifying 120 dog breeds using transfer learning. Built and run in Google Colab to take advantage of free GPU access.
Problem
Given an image of a dog, predict its breed (120 classes).
Data
From Kaggle's Dog Breed Identification competition. Place the unzipped dataset in Google Drive at drive/MyDrive/DogVision/. ~10,000 labelled training images, ~10,000 unlabelled test images.
Requirements

TensorFlow + TensorFlow Hub
pandas, NumPy, matplotlib, scikit-learn
Google Colab with GPU runtime enabled

Model
MobileNetV2 via TensorFlow Hub with a custom classification head. Images are resized to 224×224 and normalised. Training uses batches of 32 with early stopping and TensorBoard callbacks.
Usage
Run all cells top to bottom. The notebook is organised as follows:

Data loading and EDA
Preprocessing — images to tensors, batching
Model building and training (start with 1000 images, then scale to full dataset)
Saving and loading models
Predictions on test data
Custom images — upload your own dog photos to drive/MyDrive/DogVision/dog-breed-identification/my-dog-photos/ and the model will predict the breed

The base model used was creating following ZTM's ML course. This is a further adapted model to better fit the needs of dog breed classification.
