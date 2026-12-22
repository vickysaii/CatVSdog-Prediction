# 🐱🐶 Cat vs Dog Image Classifier

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vickysaii/CatVSdog-Prediction/blob/main/Cats_Vs_Dogs.ipynb)

Show the model a photo and it says **cat** or **dog**. It is a hands-on introduction to **CNNs** (neural networks designed for images), built from scratch without a pre-trained model.

---

## 🏆 Result
**82% accuracy** on unseen photos.

![Training and validation curves](docs/training.png)

After about 3 rounds the test score levels off while the training score keeps rising: the model is starting to memorise the training photos.

## 🧠 Model

```mermaid
flowchart LR
    A[🖼️ 128x128 photo] --> B[Conv 32] --> C[Conv 64] --> D[Conv 128] --> E[Dense 128 + Dropout] --> F[🐱 or 🐶]
```

| Item | Detail |
|---|---|
| 📚 Data | `cats_vs_dogs` from TensorFlow Datasets (downloads automatically) |
| ✂️ Split | 80% training, 20% testing |
| 🔁 Training | 5 rounds, batches of 32 |

## 🚀 Run it
Click the Colab button and choose a GPU runtime, or:
```bash
pip install tensorflow tensorflow-datasets matplotlib seaborn scikit-learn notebook
jupyter notebook Cats_Vs_Dogs.ipynb
```

## 🔭 Ideas to improve
- 🔄 Data augmentation (flip and rotate photos)
- 🧱 Transfer learning with MobileNet or EfficientNet

---

## 👨‍💻 Author

**Annarapu Virupaksh (Vicky)**
Generative AI · Agentic AI · Computer Vision
GitHub: [@vickysaii](https://github.com/vickysaii)

⭐ If this project helped you, give it a [star](https://github.com/vickysaii/CatVSdog-Prediction).
