# **Deep Learning Experiments on MNIST: MLP and VGG-Style CNN Architectures**  

---

## **Abstract**
This repository presents the implementation and comparative evaluation of two supervised learning challenges on the MNIST dataset using deep neural architectures. Challenge 2 investigates enhanced Multilayer Perceptrons (MLPs) incorporating modern training heuristics, while Challenge 3 explores a compact VGG-inspired Convolutional Neural Network (CNN). Both models were trained under a strict limit of 30 epochs, with results matching or surpassing the top historical course performances.

---

## **1. Introduction**
The MNIST dataset serves as a classical benchmark for image classification models. Its simplicity makes it ideal for studying the behavior of neural architectures and training strategies.  
This project was completed as part of the **Deep Learning** course taught by **Prof. Alessandro Bria**, and includes two independent challenges:

- **Challenge 2:** Improve an MLP using methods discussed in course modules  
- **Challenge 3:** Implement a VGG-like CNN to achieve state-of-the-art accuracy  

The full methodology, architecture diagrams, experiments, and results are documented in the included notebooks.

---

## **2. Challenge 2 — Enhanced Multilayer Perceptron**

### **2.1 Objective**
To implement a deeper and better-regularized MLP and achieve:

- **≥ 99.0% accuracy**  
- **Within 30 training epochs**

### **2.2 Architecture Overview**
The model features:
- 784-dimensional input  
- Multiple dense layers  
- Batch normalization for stable gradients  
- Dropout for regularization  
- ReLU activations  
- 10-unit softmax classifier  

<p align="center">
  <img src="assets/challenge2.png" width="550">
</p>

### **2.3 Results**
- **Final Accuracy:** **99.21% (30 epochs)**  
- **Behavior:** Stable loss curve, minimal overfitting, smooth convergence  

<p align="center">
  <img src="assets/challenge2_results.png" width="550">
</p>

Notebook: `Challenge_2.ipynb`

---

## **3. Challenge 3 — VGG-Style Convolutional Neural Network**

### **3.1 Objective**
To design and optimize a compact VGG-inspired CNN capable of achieving:  

- **≥ 99.5% accuracy**  
- **Within 30 epochs**

### **3.2 Architecture Description**
The architecture suggested by Prof. Bria includes:

- Two 3×3 conv layers (32 filters) → MaxPool  
- Two 3×3 conv layers (64 filters) → MaxPool  
- Dense layer with 512 units  
- Dropout  
- Softmax classifier  

<p align="center">
  <img src="assets/challenge3.png" width="650">
</p>

### **3.3 Results**
From the final experiment (`Challenge_3_best.ipynb`):

- **Final Training Accuracy:** **99.59%** at **epoch 30**  
- **Final Validation Accuracy:** **99.68%** at **epoch 30**  
- **Best Validation Accuracy:** **99.75%** at **epoch 18**  

The model exhibits fast and stable convergence, with very small generalization gap thanks to dropout and normalization.

<p align="center">
  <img src="assets/challenge3_results.png" width="550">
</p>

Notebook: `Challenge_3.ipynb`

---

## **4. Experimental Setup**

### **4.1 Dataset**
- MNIST (28×28 grayscale images)  
- 60,000 training samples  
- 10,000 test samples  

### **4.2 Training Hyperparameters**
| Hyperparameter | Value |
|----------------|-------|
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Batch Size | 64 |
| Epochs | 30 |
| Loss Function | Cross-Entropy |

---

## **5. Discussion**
Key observations:
- Deeper MLPs significantly benefit from normalization and dropout  
- CNNs naturally outperform MLPs due to spatial feature extraction  
- Compact VGG-like models achieve excellent results with low computational cost  
- Regularization ensures strong generalization even in small datasets like MNIST  

Challenge 3 exceeds Challenge 2 in both performance and robustness, confirming the superiority of convolutional architectures for image data. The updated results (best validation accuracy **99.75%**) confirm that careful tuning of training dynamics can push accuracy close to the practical ceiling on MNIST.

---

## **6. Repository Structure**

```
.
├── Challenge_2_todo_100_epoch.ipynb
├── Challenge_3_best.ipynb
├── assets/
│   ├── challenge2_screenshot.png
│   ├── challenge3_screenshot.png
│   ├── challenge2_results.png
│   ├── challenge3_results.png
└── README.md
```

---

## **7. Conclusion**
This project demonstrates the progression from enhanced MLP models to high-performing CNNs on MNIST. The results—**99.01%** (MLP) and **99.75%** best validation accuracy (CNN), validating the effectiveness of the implemented architectures and training strategies.

---

## **8. Acknowledgements**
I thank **Prof. Alessandro Bria** for his guidance and curriculum structure, which made these experiments insightful and rewarding.

---

