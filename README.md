# -BracU-CSE427-Lab-Assignment
ML couse code file with Dataset
# CSE427: Machine Learning Lab


My lab work for **CSE427 (Machine Learning)** at **BRAC University**.
This repository has the code from all 6 labs, starting from basic data handling
with pandas and ending with a neural network built from scratch.

---

## Table of Contents

- [Labs at a Glance](#labs-at-a-glance)
- [Lab Details](#lab-details)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Tools and Libraries](#tools-and-libraries)
- [What I Learned](#what-i-learned)
- [Author](#author)

---

## Labs at a Glance

| Lab | Topic | Type |
|-----|-------|------|
| [Lab 1](./Lab-1-Basic-Pandas) | Basic pandas | Data handling |
| [Lab 2](./Lab-2-Decision-Tree-and-Random-Forest) | Decision Tree and Random Forest | Classification |
| [Lab 3](./Lab-3-AdaBoost-Classification) | AdaBoost Classification | Ensemble (Boosting) |
| [Lab 4](./Lab-4-Logistic-Regression) | Logistic Regression | Classification |
| [Lab 5](./Lab-5-Gradient-Boosting-Classification) | Classification with Gradient Boosting | Ensemble (Boosting) |
| [Lab 6](./Lab-6-Multi-Layer-Perceptron) | Multi Layer Perceptron | Neural Network |

---

## Lab Details

### Lab 1: Basic pandas
Getting comfortable with pandas: loading datasets, inspecting them, selecting and
filtering data, handling missing values and doing basic transformations.
This is the base for every lab after it.

### Lab 2: Decision Tree and Random Forest
Tree-based classification. A single Decision Tree is compared with a Random Forest
(many trees voting together), looking at how the ensemble improves accuracy and
reduces overfitting.

### Lab 3: AdaBoost Classification
Boosting with AdaBoost. Weak learners are trained one after another, and each new
learner focuses more on the samples the previous ones got wrong.

### Lab 4: Logistic Regression
Binary classification with logistic regression: the sigmoid function, predicting
probabilities, and evaluating the model.

### Lab 5: Classification with Gradient Boosting
Gradient Boosting for classification. Each new tree is fit to correct the errors
(residuals) of the model built so far. It is compared with the earlier ensemble methods.

### Lab 6: Multi Layer Perceptron
A Multi Layer Perceptron built **from scratch with NumPy** and trained on the XOR problem.

- Architecture: 2 inputs, 2 hidden layers with 2 neurons each, 1 output
- Sigmoid activation in every layer
- Forward pass and **backpropagation** implemented by hand
- Loss: Mean Squared Error, `E = 1/2 (y_hat - y)^2`
- Weights updated with gradient descent

---

## Repository Structure

```
CSE427-Machine-Learning-Lab/
│
├── Lab-1-Basic-Pandas/
├── Lab-2-Decision-Tree-and-Random-Forest/
├── Lab-3-AdaBoost-Classification/
├── Lab-4-Logistic-Regression/
├── Lab-5-Gradient-Boosting-Classification/
├── Lab-6-Multi-Layer-Perceptron/
│
└── README.md
```

---

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**2. Install the libraries**

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

**3. Open a notebook**

```bash
jupyter notebook
```

Then open any lab folder and run the `.ipynb` file.
The notebooks also work on [Google Colab](https://colab.research.google.com/) if
you upload them there.

---

## Tools and Libraries

- **Python 3**
- **NumPy**: numerical computing (used for the MLP from scratch)
- **pandas**: data loading and manipulation
- **Matplotlib**: plots and visualisation
- **scikit-learn**: models and evaluation metrics
- **Jupyter Notebook / Google Colab**

---

## What I Learned

- Working with real datasets using pandas
- How tree-based models and ensembles (Random Forest, AdaBoost, Gradient Boosting) work
- Why boosting and bagging often beat a single model
- How logistic regression turns a linear model into a classifier
- How a neural network learns: forward pass, loss, backpropagation and weight updates

---

## Note

This repository is for learning and reference. If you are taking the course,
please try the labs yourself first.

---

## Author

**Zeehan**
BSc in Computer Science, BRAC University

[GitHub](https://github.com/<your-username>)

If this repo helped you, a star is always appreciated.
