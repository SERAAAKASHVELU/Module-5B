# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim
To create and display a Pandas DataFrame from a dictionary and apply custom row index labels.

## 🧠 Algorithm
1. Import the `pandas` and `numpy` libraries.
2. Create a dictionary named `exam_data` with the keys `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. Create a list named `labels` with custom index labels.
4. Create a DataFrame using the dictionary and index labels.
5. Print the DataFrame.

## 💻 Program
```python
import pandas as pd
import numpy as np

exam_data = {
    "name": [
        "Anastasia", "Dima", "Katherine", "James", "Emily",
        "Michael", "Matthew", "Laura", "Kevin", "Jonas"
    ],
    "score": [12.5, 9, 16.5, np.nan, 9, 20, 14.5, np.nan, 8, 19],
    "attempts": [1, 3, 2, 3, 2, 3, 1, 1, 2, 1],
    "qualify": [
        "yes", "no", "yes", "no", "no",
        "yes", "yes", "no", "no", "yes"
    ]
}

labels = ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j"]

data_frame = pd.DataFrame(exam_data, index=labels)

print(data_frame)
```

## Output
```text
        name  score  attempts qualify
a  Anastasia   12.5         1     yes
b       Dima    9.0         3      no
c  Katherine   16.5         2     yes
d      James    NaN         3      no
e      Emily    9.0         2      no
f    Michael   20.0         3     yes
g    Matthew   14.5         1     yes
h      Laura    NaN         1      no
i      Kevin    8.0         2      no
j      Jonas   19.0         1     yes
```

## Result
The program creates and displays a Pandas DataFrame with the specified data and custom index labels.
