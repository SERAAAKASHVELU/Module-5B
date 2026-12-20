# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 Aim
To use Pandas to join two DataFrames row-wise and assign the combined data to a new DataFrame.

## 🧠 Algorithm
1. Import the `pandas` library.
2. Create the first DataFrame from `student_data1`.
3. Create the second DataFrame from `student_data2`.
4. Use `pd.concat()` with `axis=0` to combine the DataFrames by rows.
5. Print the new DataFrame.

## 💻 Program
```python
import pandas as pd

student_data1 = {
    "name": ["Ava", "Ben"],
    "score": [85, 92]
}

student_data2 = {
    "name": ["Chris", "Dana"],
    "score": [78, 95]
}

data_frame1 = pd.DataFrame(student_data1)
data_frame2 = pd.DataFrame(student_data2)

combined_data = pd.concat(
    [data_frame1, data_frame2],
    axis=0,
    ignore_index=True
)

print(combined_data)
```

## Output
```text
    name  score
0    Ava     85
1    Ben     92
2  Chris     78
3   Dana     95
```

## Result
The program concatenates the two DataFrames row-wise and stores the combined data in a new DataFrame.
