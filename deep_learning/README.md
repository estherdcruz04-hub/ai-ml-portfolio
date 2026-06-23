# 🧠 Deep Learning Projects

## Fashion MNIST – ANN Classification
**File:** `fashion_mnist_ann.ipynb`

Builds and trains a fully connected Artificial Neural Network on the Fashion MNIST dataset (10 clothing categories).

- **Dataset:** Built-in via `tf.keras.datasets.fashion_mnist` (no download needed)
- **Classes:** T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle Boot
- **Preprocessing:** Normalized pixels (÷255), reshaped to flat 784-vector, one-hot encoded labels
- **Architecture:**
  ```
  Dense(256, relu) → Dense(128, relu) → Dense(64, relu) → Dense(10, softmax)
  ```
- **Optimizer:** Adam | **Loss:** Categorical Crossentropy
- **Callback:** TensorBoard (logs training accuracy & loss per epoch)
- **Extras:** Model saved as `.h5`, reloaded and verified with `model.summary()`
- **Framework:** TensorFlow / Keras
