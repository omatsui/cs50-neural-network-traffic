# Traffic Sign Classification (CS50AI)

## Overview

This project is part of CS50’s Introduction to Artificial Intelligence with Python.  
The goal is to build a convolutional neural network (CNN) using TensorFlow to classify traffic signs from images.

The model is trained on the German Traffic Sign Recognition Benchmark (GTSRB) dataset, which contains 43 categories of road signs.

---

## Approach

Initially, I trained the model on a reduced dataset (with fewer categories) to speed up experimentation and debugging.  
However, when I switched to the full dataset, the model performed poorly.

This required redesigning the neural network architecture.  
In particular, I improved the model by:
- Adjusting the number of convolutional filters
- Adding more layers for better feature extraction
- Replacing Flatten with GlobalAveragePooling2D to reduce overfitting

After these changes, the model achieved significantly better performance and more stable training.

---

## Results

The final model achieved strong accuracy on both training and testing datasets, demonstrating good generalization.

---

## How to Run

```bash
python traffic.py gtsrb
```

---
## Dataset
You can find full dataset [here](https://cdn.cs50.net/ai/2023/x/projects/5/gtsrb.zip).
You can find smaller version of dataset [here](https://cdn.cs50.net/ai/2023/x/projects/5/gtsrb-small.zip).