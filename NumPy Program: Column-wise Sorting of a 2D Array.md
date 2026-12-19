# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
~~~python
arr_2d = np.array([[3, 7, 1], [9, 2, 6], [4, 8, 5]])
# Sort each row
sorted_rows = np.sort(arr_2d, axis=1)
print(sorted_rows)
# Output: [[1 3 7]
# [2 6 9]
# [4 5 8]]
# Sort each column
sorted_columns = np.sort(arr_2d, axis=0)
print(sorted_columns)
# Output: [[3 2 1]
# [4 7 5]
# [9 8 6]]
~~~

## Output
<img width="226" height="78" alt="image" src="https://github.com/user-attachments/assets/5c344664-fa51-4605-a611-82c0e51e67a4" />

## Result
a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.
