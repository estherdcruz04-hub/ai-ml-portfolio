# 👁️ Computer Vision Projects

## 1. Image Classification – Cats vs Dogs
**File:** `image_classification.ipynb`

Classifies cat and dog images using traditional ML on raw pixel features.

- **Dataset:** Cats vs Dogs → [Kaggle](https://www.kaggle.com/c/dogs-vs-cats)
- **Preprocessing:** Resized images to 15×15, flattened, StandardScaler
- **Models:** Logistic Regression · Decision Tree · Random Forest
- **Tuning:** GridSearchCV on `n_estimators`, `max_depth`, `criterion`, `max_features`
- **Output:** Best params + final accuracy comparison

---

## 2. Transfer Learning – VGG16
**File:** `transfer_learning_vgg16.ipynb`

Fine-tunes a pre-trained VGG16 (ImageNet) for binary cat/dog classification.

- **Dataset:** Cats vs Dogs Small (local) → [Kaggle](https://www.kaggle.com/c/dogs-vs-cats)
- **Base Model:** VGG16 with frozen convolutional layers
- **Custom Head:** Flatten → Dense(256, ReLU) → Dropout(0.5) → Dense(1, Sigmoid)
- **Optimizer:** SGD (lr=0.001, momentum=0.9)
- **Data Augmentation:** Rotation, shift, zoom, horizontal flip
- **Framework:** TensorFlow / Keras

---

## 3. Face Recognition
**File:** `face_recognition.ipynb`

Detects faces in JPEG images using OpenCV's Haar Cascade classifier.

- **Library:** OpenCV (`cv2`)
- **Detector:** `haarcascade_frontalface_default.xml`
- **Output:** Bounding boxes drawn on detected faces, displayed with `cv2.imshow`
- **Input:** Local `.jpg` files from Downloads folder
