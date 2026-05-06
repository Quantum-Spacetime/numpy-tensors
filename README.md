# NumPy Tensor Practice

A hands-on learning repository for tensor operations using NumPy.

## Topics Covered

| Notebook | Topics |
|----------|--------|
| `01_tensor_basics.ipynb` | Creating tensors, shape, rank, dtype |
| `02_indexing_slicing.ipynb` | Indexing, slicing, boolean masks |
| `03_reshaping.ipynb` | reshape, transpose, squeeze, expand_dims |
| `04_math_operations.ipynb` | Element-wise ops, broadcasting rules |
| `05_linear_algebra.ipynb` | dot, matmul, einsum, decompositions |
| `06_advanced_einsum.ipynb` | Einstein summation notation deep dive |

## Setup

```bash
pip install numpy jupyter matplotlib
jupyter lab
```

## Quick Start

```python
import numpy as np

# A rank-3 tensor (batch of matrices)
T = np.random.randn(4, 3, 3)
print(T.shape)   # (4, 3, 3)
print(T.ndim)    # 3  — rank
```
