## Installation

### From PyPI (Recommended)(WIP meanwhile download release from github)

The easiest way to get started is by installing the prebuilt wheel from PyPI:

```bash
pip install omar
```

This includes a precompiled Fortran backend for best performance. No compiler setup is needed.

### From Source (For Development)

If you want to develop or modify `omar`, you can build it from source. You'll need:

* A Fortran compiler (e.g., `gfortran`, `ifort`)
* NumPy (which includes `f2py`)
* OpenBlas or another LAPACK installation
* OpenMP

Example build command:

```bash
python -m numpy.f2py -c --f90flags="-fopenmp" -m backend ./omar/backend.f90 -lgomp -lblas -llapack
```

Refer to `meson.build` for detailed build instructions.

---

## Basic Usage

To get started, let's build a simple regression model with `omar`.

First, we generate some synthetic training data. In this example, the response variable is a noisy nonlinear function of three input features:

```python
import numpy as np
from omar import OMAR

np.random.seed(0)

x = np.random.normal(2, 1, size=(1000, 3))
noise = np.random.normal(size=1000)
y = ((x[:, 0] + np.maximum(0, (x[:, 0] - 1)) +
      np.maximum(0, (x[:, 0] - 1)) * x[:, 1] +
      np.maximum(0, (x[:, 0] - 1)) * np.maximum(0, (x[:, 1] - 0.8))) +
     0.12 * noise)
```

Next, we initialize the `OMAR` model with a generous amount of maximal model size:

```python
model = OMAR(max_nbases=11)
```

We now fit the model to the data using the `find_bases` method. This executes the core grow-prune algorithm that builds an adaptive spline model tailored to the input data:

```python
lof = model.find_bases(X, y)
print(f"Final Lack of Fit (LOF): {lof:.4f}")
```

Example output:

```
Final Lack of Fit (LOF): 0.0153
```

Once fitted, we can inspect the model. The model object has a human-readable string representation that outlines the selected basis functions:

```python
print("\nModel Structure:")
print(model)
```

Example output, where a small "₊" indicates positive i.e. max(x, 0):

```
Model Structure:
omar (Open Multivariate Adaptive Regression) Model
Basis functions: 
6.4432422889172365 * 1 + 
1.04 * (x[0] - 0.0) + 
0.96 * (x[0] - 1.0066386245768646)₊ + 
1.00 * (x[0] - 1.0066386245768646)₊(x[1] - 0.0) + 
1.01 * (x[0] - 1.0066386245768646)₊(x[1] - 0.8110550447962639)₊
```

We can use the trained model just like a function to make predictions:

```python
y_pred = model(X)
```

Finally, we compute the mean squared error to assess model performance on the training set:

```python
mse = np.mean((y - y_pred)**2)
print(f"\nMean Squared Error on training data: {mse:.4f}")
```

Example output:

```
Mean Squared Error on training data: 0.0149
```

---

That’s it! You’ve trained and evaluated your first `omar` model. For more examples and visualization tools, check out the [examples](https://github.com/Helge-Stein-Group/omar/tree/main/examples) folder in the repository.