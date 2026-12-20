# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
~~~python
import numpy as np

def replace_second_column(original_array, new_column):
    """
    Replace the second column (index 1) of a 2D NumPy array with a new column.
    """
    # Validate dimensions
    if original_array.ndim != 2:
        raise ValueError("Input array must be 2D.")
    if new_column.ndim != 1:
        raise ValueError("New column must be 1D.")
    if original_array.shape[0] != new_column.shape[0]:
        raise ValueError("New column length must match number of rows in the original array.")

    # Delete the second column (index 1)
    array_without_second = np.delete(original_array, 1, axis=1)

    # Insert the new column at index 1
    updated_array = np.insert(array_without_second, 1, new_column, axis=1)

    return updated_array

if __name__ == "__main__":
    try:
        # Example: Get input from user
        rows = int(input("Enter number of rows: "))
        cols = int(input("Enter number of columns: "))
        if cols < 2:
            raise ValueError("Array must have at least 2 columns.")

        # Read original array
        print("Enter elements of the array row-wise:")
        data = []
        for _ in range(rows):
            row = list(map(float, input().split()))
            if len(row) != cols:
                raise ValueError("Each row must have exactly {} elements.".format(cols))
            data.append(row)

        original_array = np.array(data)

        # Read new column
        print("Enter elements of the new column:")
        new_col_data = list(map(float, input().split()))
        if len(new_col_data) != rows:
            raise ValueError("New column must have exactly {} elements.".format(rows))
        new_column = np.array(new_col_data)

        # Replace second column
        updated_array = replace_second_column(original_array, new_column)

        # Display result
        print("\nUpdated Array:")
        print(updated_array)

    except ValueError as ve:
        print("Error:", ve)
    except Exception as e:
        print("Unexpected error:", e)
~~~
## Output
<img width="498" height="551" alt="image" src="https://github.com/user-attachments/assets/162a7eed-5474-415b-a4da-7d1fa6be89c5" />

## Result
a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.
