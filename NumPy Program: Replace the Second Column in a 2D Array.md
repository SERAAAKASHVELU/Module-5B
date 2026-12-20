# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a NumPy program that deletes the second column from a 2D array and inserts a new column in its place.

## 🧠 Algorithm
1. Import NumPy.
2. Get the array dimensions, array elements, and replacement column from the user.
3. Use `np.delete()` to remove the second column (index `1`).
4. Use `np.insert()` to insert the new column at index `1`.
5. Print the updated array.

## 🧾 Program
```python
import numpy as np

rows = int(input("Enter the number of rows: "))
columns = int(input("Enter the number of columns (at least 2): "))

print(f"Enter {rows * columns} array elements row by row:")
values = list(map(int, input().split()))
array = np.array(values).reshape(rows, columns)

print(f"Enter {rows} values for the new column:")
new_column = np.array(list(map(int, input().split()))).reshape(rows, 1)

array_without_second_column = np.delete(array, 1, axis=1)
updated_array = np.insert(
    array_without_second_column, 1, new_column, axis=1
)

print("Updated array:")
print(updated_array)
```

## Output
```text
Enter the number of rows: 3
Enter the number of columns (at least 2): 3
Enter 9 array elements row by row:
1 2 3 4 5 6 7 8 9
Enter 3 values for the new column:
10 11 12
Updated array:
[[ 1 10  3]
 [ 4 11  6]
 [ 7 12  9]]
```

## Result
The program removes the original second column and inserts the new column at the same position.
