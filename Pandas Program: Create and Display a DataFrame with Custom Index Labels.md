# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
~~~python
# Step 1: Import Libraries
import pandas as pd
import numpy as np

# Step 2: Create Dictionary
exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily'],
    'score': [12.5, 9, 16.5, np.nan, 9],
    'attempts': [1, 3, 2, 3, 2],
    'qualify': ['yes', 'no', 'yes', 'no', 'yes']
}

# Step 3: Create custom index labels
labels = ['a', 'b', 'c', 'd', 'e']

# Step 4: Create DataFrame with custom index
try:
    df = pd.DataFrame(exam_data, index=labels)
except Exception as e:
    print(f"Error creating DataFrame: {e}")
    exit(1)

# Step 5: Display Output
print("📊 Exam Data DataFrame:")
print(df)
~~~

## Output
<img width="532" height="390" alt="image" src="https://github.com/user-attachments/assets/42260970-6014-4ab7-b7a0-71ba30ed6ded" />

## Result
 a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.
