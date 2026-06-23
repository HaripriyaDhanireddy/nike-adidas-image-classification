

```
# 👟 Nike vs Adidas Image Classification using Deep Learning

A Convolutional Neural Network (CNN) model that classifies product images as **Nike** or **Adidas** using TensorFlow and Keras.

---

## 📌 Features

- Classifies images into Nike or Adidas categories
- Uses grayscale image preprocessing and resizing to 120×120
- Deep CNN architecture with multiple Conv2D and MaxPooling layers
- Trained using Adam optimizer with categorical cross-entropy loss
- Achieves up to 77% accuracy after 10 epochs

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Deep Learning | TensorFlow, Keras |
| Data Processing | NumPy, PIL (Pillow) |
| Visualization | Matplotlib |
| Model | Convolutional Neural Network (CNN) |
| Platform | Google Colab |

---

## 📂 Project Structure

```
nike-adidas-image-classification/
│
├── deeplearning_imagedetection_project.ipynb   # Main notebook with full code
├── train/                                       # Training images (NIKE_ / ADIDAS_ prefix)
└── test/                                        # Test images
```

---

## 🧠 Model Architecture

```
Input (120x120 grayscale image)
  → Conv2D(32) → Conv2D(32) → MaxPooling
  → Conv2D(64) → Conv2D(64) → MaxPooling
  → Conv2D(64) → Conv2D(64) → MaxPooling
  → Flatten
  → Dense(512, ReLU)
  → Dense(2, Softmax)   ← Nike or Adidas
```

---

## ⚙️ How to Run

### 1. Open in Google Colab
Upload the notebook to [Google Colab](https://colab.research.google.com)

### 2. Upload Dataset
Upload your Nike and Adidas images to:
- `/content/train/` — images prefixed with `NIKE_` or `ADIDAS_`
- `/content/test/` — test images

### 3. Run all cells
The notebook will:
- Load and preprocess images
- Build and train the CNN model
- Predict on new images

---

## 📊 Training Results

| Epoch | Accuracy |
|---|---|
| 1 | 48% |
| 5 | 73% |
| 9 | 77% |
| 10 | 75% |

---

## 🔍 Sample Prediction

Model output for a Nike image:
```
[[0.63, 0.37]]   →  Nike (63% confidence)
```

---

## 📦 Dataset

Images are labeled by filename prefix:
- `NIKE_` → Nike product
- `ADIDAS_` → Adidas product

---

## 👩‍💻 Author

**Dhanireddy Haripriya**
B.Tech in Computer Science & Engineering — RGUKT Ongole
📧 haripriya0356@gmail.com
🔗 GitHub — https://github.com/HaripriyaDhanireddy
```

