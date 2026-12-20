# NumPy Program: Find Indices Where Elements in Array x Are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To use NumPy to find the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. Import NumPy.
2. Define two NumPy arrays, `x` and `y`, with the same shape.
3. Compare the arrays using `x >= y`.
4. Use `np.where()` to find the indices where the condition is true.
5. Print the indices.

## 🧾 Program
```python
import numpy as np

x = np.array([1, 5, 3, 7])
y = np.array([2, 5, 1, 8])

indices = np.where(x >= y)[0]

print("Indices where x >= y:", indices)
```

## Output
```text
Indices where x >= y: [1 2]
```

## Result
The program finds and prints the indices where each element in `x` is greater than or equal to its corresponding element in `y`.
