# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a NumPy program that sorts the elements in each column of a 2D array in ascending order.

## 🧠 Algorithm
1. Import NumPy.
2. Get the number of rows and columns from the user.
3. Input the array elements and create a 2D NumPy array.
4. Use `np.sort()` with `axis=0` to sort each column in ascending order.
5. Display the original and sorted arrays.

## 🧾 Program
```python
import numpy as np

rows = int(input("Enter the number of rows: "))
columns = int(input("Enter the number of columns: "))

print(f"Enter {rows * columns} numbers row by row:")
values = list(map(int, input().split()))

array = np.array(values).reshape(rows, columns)
sorted_array = np.sort(array, axis=0)

print("Original array:")
print(array)

print("Column-wise sorted array:")
print(sorted_array)
```

## Output
```text
Enter the number of rows: 3
Enter the number of columns: 2
Enter 6 numbers row by row:
3 6 1 5 2 4
Original array:
[[3 6]
 [1 5]
 [2 4]]
Column-wise sorted array:
[[1 4]
 [2 5]
 [3 6]]
```

## Result
The program sorts each column of the 2D NumPy array in ascending order and displays the result.
