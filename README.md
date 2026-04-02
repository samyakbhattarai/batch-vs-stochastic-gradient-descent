# Comparison between Batch Gradient Descent and Stochastic Gradient Descent for **Small** and **Large** datasets
---
This notebook involves the comparison between Batch Gradient Descent and Stochastic Gradient Descent for small and large datasets. This is a univariate implementation
of linear regression. This notebook is created as part of my journey of learning the foundations of machine learning. This project involves the use of python modules
numpy and matplotlib, through which the gradient descent formula and linear regression is implemented.<br>
The goal of this project was to understand:
- Comparison between Batch Gradient Descent and Stocastic Gradient Descent
- Calculating the predicted value and gradients through vector multiplication
- Optimize batch gradient descent for larger datasets


## What this project does?

- Generate synthetic data using function `4x + 3 + noise`
- Calculate **Batch Gradient Descent** and **Stochastic Gradient Descent** using dot vector product
- Compare **BGD** and **SGD** against large and small datasets
- Compare the time for calculating the two different types of gradient descent
---

`Epochs = 50, small sample size = 1000 and large sample size = 10000000`

## Observation

### Batch Gradient Descent and Stochastic Gradient Descent for **Small Datasets**


#### Batch Gradient Descent
- Converges smoothly
- Stable loss curve
- Slightly slower per update but efficient
- `Time for epoch = 50: 0.0015 seconds, Final Loss: 1.7051`

### Stochastic Gradient Descent
- Faster updates
- Noisy loss curve
- Converges quickly but with fluctuations
- `Time for epoch = 50: 0.0021 seconds, Final Loss: 4.5200`

Loss vs Epoch Graph (Small Dataset)<br>
<img src="image/small_dataset.png" width="400" alt="Large Dataset"/><br>

---
### Batch Gradient Descent and Stochastic Gradient Descent for **Large Datasets**

#### Batch Gradient Descent
- Computationally Expensive
- Slower per epoch
- Stable convergence
- `Time for epoch = 50: 5.3944 seconds, Final Loss: 2.6382`

### Stochastic Gradient Descent
- Much faster updates
- Handles large dataset efficiently
- Noisy but reaches optimum faster
- `Time for epoch = 50: 0.0735 seconds, Final Loss: 0.0405`

Loss vs Epoch Graph (Large Dataset)<br>
<img src="image/large_dataset.png" width="400" alt="Large Dataset"/><br>

---
#### Combined side by side comparison between BGD and SGD
<img src="image/Loss_comparison_epoch_50.png" alt="Comparison" width="600"/>

---

## Conclusion
- Stochastic Gradient Descent is very efficient for **large datasets** and fast
- Batch Gradient Descent is efficient for **small datasets** and stable

# How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/samyakbhattarai/batch-vs-stochastic-gradient-descent.git
cd batch-vs-stochastic-gradient-descent
```

---

### 2. Install Dependencies

```bash
pip install numpy matplotlib
```

---

### 3. Run the Notebook

```bash
jupyter notebook
```

Then open:

```
Batch_SGD_comparison.ipynb
```

---

### 4. Run All Cells

- Execute all cells to:
  - Generate data
  - Train models
  - Plot graphs

---

