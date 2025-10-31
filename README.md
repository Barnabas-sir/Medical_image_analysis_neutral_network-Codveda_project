# Project Summary – Neural Network Classification (Medical MNIST)

In this project, a feed-forward neural network was built and trained using TensorFlow/Keras to classify medical images from the Medical MNIST dataset (AbdomenCT, BreastMRI, ChestCT, CXR, Hand, and HeadCT). The data was preprocessed using ImageDataGenerator, which handled image resizing, normalization, and dataset splitting (80% training, 20% validation).

A baseline neural network was designed with two hidden layers using ReLU activation and optimized with Adam. The model was trained and evaluated through accuracy and loss curves, achieving about 96–98% accuracy after tuning.

Hyperparameter tuning focused on adjusting the learning rate, batch size, and regularization (dropout). Reducing the learning rate improved performance, while excessive dropout reduced learning ability — demonstrating the trade-off between regularization and accuracy.

Overall, the tuned model achieved strong performance with good generalization and minimal overfitting.

