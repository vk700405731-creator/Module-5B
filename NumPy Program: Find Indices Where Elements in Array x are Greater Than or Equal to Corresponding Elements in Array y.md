# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
~~~python
import numpy as np

def find_indices_greater_equal(x, y):
    """
    Finds indices where elements in array x are greater than or equal
    to their corresponding elements in array y.
    """
    # Validate that both arrays have the same shape
    if x.shape != y.shape:
        raise ValueError("Arrays x and y must have the same shape.")

    # Condition: x >= y
    condition = x >= y

    # Get indices where condition is True
    indices = np.where(condition)[0]  # [0] extracts the first element of tuple (row indices)

    return indices

if __name__ == "__main__":
    try:
        # Define NumPy arrays (example)
        x = np.array([5, 2, 8, 6, 3])
        y = np.array([3, 2, 7, 10, 3])

        # Find indices
        indices = find_indices_greater_equal(x, y)

        # Print results
        print("Array x:", x)
        print("Array y:", y)
        print("Indices where x >= y:", indices)
        print("Values at these indices in x:", x[indices])
        print("Values at these indices in y:", y[indices])

    except Exception as e:
        print("Error:", e)
~~~

## Output
<img width="505" height="333" alt="image" src="https://github.com/user-attachments/assets/773a5028-1c0c-4770-b062-59efa09d651b" />

## Result
a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.
