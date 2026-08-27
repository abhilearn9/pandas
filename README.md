# NumPy Basics Practice

## 📌 Project Overview

This project is a beginner-level practice project created to learn the basics of **NumPy** in Python.

NumPy is a Python library commonly used for working with numerical data and arrays. In this project, I practiced creating arrays, performing mathematical operations, checking array dimensions and shapes, combining arrays, searching for values, sorting, finding unique values, reshaping arrays, and creating arrays with zeros.

---

## 🛠️ Library Used

The main library used in this project is:

```python
import numpy as np
```

### NumPy

NumPy provides tools for working with numerical data and multidimensional arrays.

---

## 📚 Topics Covered

This project covers the following NumPy concepts:

1. Creating NumPy arrays
2. Calculating the mean
3. Calculating the sum
4. Finding the minimum value
5. Checking array dimensions
6. Checking array shape
7. Creating 2D arrays
8. Concatenating arrays
9. Checking whether a value exists
10. Finding the position of a value
11. Creating number sequences with `arange()`
12. Sorting arrays
13. Finding unique values
14. Reshaping arrays
15. Creating arrays filled with zeros

---

## 1. Creating a NumPy Array

I created a one-dimensional NumPy array using `np.array()`:

```python
x = np.array([1,2,3,5,8,11,23,67,89,91,98])
```

`np.array()` converts a list into a NumPy array.

---

## 2. Finding the Mean

```python
x.mean()
```

The `mean()` function calculates the average of all the values in the array.

---

## 3. Finding the Sum

```python
x.sum()
```

The `sum()` function adds all the values in the array and gives the total.

---

## 4. Finding the Minimum Value

```python
x.min()
```

The `min()` function finds the smallest value in the array.

---

## 5. Checking the Number of Dimensions

```python
x.ndim
```

The `ndim` attribute tells us how many dimensions the array has.

For example:

* A simple list of numbers → 1 dimension
* A table with rows and columns → 2 dimensions

---

## 6. Checking the Shape

```python
x.shape
```

The `shape` attribute tells us the size of the array.

For a one-dimensional array, it tells us the number of elements.

---

## 7. Creating a 2D Array

Two Python lists were created:

```python
a = [12,89,90,23,56,5,3,2]
b = [5,78,9,8,5,9,0,11]
```

They were then combined into a NumPy array:

```python
c = np.array([a,b])
```

This creates a two-dimensional array with **2 rows and 8 columns**.

I checked this using:

```python
c.ndim
c.shape
```

---

## 8. Concatenating Arrays

I combined the two lists into one using:

```python
con = np.concatenate([a,b])
```

`np.concatenate()` joins arrays or lists together.

The result is a one-dimensional array containing the values from both `a` and `b`.

---

## 9. Checking Whether a Value Exists

```python
np.isin(con,4)
```

The `np.isin()` function checks whether the specified value exists in the array.

It returns `True` if the value is present and `False` if it is not.

---

## 10. Finding the Position of a Value

```python
np.where(con == 5)
```

The `np.where()` function finds the index positions where the value is equal to `5`.

This is useful when we want to know **where a particular value is located** in an array.

---

## 11. Creating a Sequence with `arange()`

```python
x = np.arange(3,99,4)
```

The `np.arange()` function creates a sequence of numbers.

The three values mean:

```text
3  → Starting value
99 → Stopping value
4  → Step/increase
```

The sequence starts at `3` and increases by `4`, stopping before `99`.

---

## 12. Sorting an Array

```python
x.sort()
```

The `sort()` function arranges the values in ascending order.

---

## 13. Finding Unique Values

```python
np.unique(x)
```

The `np.unique()` function returns the distinct values in an array and removes duplicate occurrences.

---

## 14. Reshaping an Array

```python
new_array = x.reshape(6,4)
```

The `reshape()` function changes the structure of an array without changing its values.

Here:

```text
6 → Number of rows
4 → Number of columns
```

So the new array has a shape of **6 × 4**.

---

## 15. Creating an Array of Zeros

```python
arr = np.zeros(5)
```

The `np.zeros()` function creates an array containing five zeros.

The result is:

```text
[0. 0. 0. 0. 0.]
```

---

## 16. Creating Numbers from 9 to 99

```python
array1 = np.arange(9,100)
```

This creates a sequence starting at `9` and stopping before `100`.

Therefore, the array contains numbers from:

```text
9, 10, 11, ... 98, 99
```

---

## 📖 NumPy Functions Used

| Function           | Purpose                            |
| ------------------ | ---------------------------------- |
| `np.array()`       | Creates a NumPy array              |
| `.mean()`          | Calculates the average             |
| `.sum()`           | Calculates the total               |
| `.min()`           | Finds the smallest value           |
| `.ndim`            | Shows the number of dimensions     |
| `.shape`           | Shows the size of the array        |
| `np.concatenate()` | Combines arrays                    |
| `np.isin()`        | Checks whether a value exists      |
| `np.where()`       | Finds the position of values       |
| `np.arange()`      | Creates a sequence of numbers      |
| `.sort()`          | Sorts an array                     |
| `np.unique()`      | Finds distinct values              |
| `.reshape()`       | Changes the array shape            |
| `np.zeros()`       | Creates an array filled with zeros |

---

## 🎯 What I Learned

Through this project, I learned the basic concepts of NumPy and how to work with numerical arrays in Python.

I learned how to create one-dimensional and two-dimensional arrays, calculate basic statistics such as the mean and sum, find minimum values, check dimensions and shapes, combine arrays, search for values, create number sequences, sort data, find unique values, reshape arrays, and create arrays containing zeros.

These are important foundational skills for **data analysis, data science, and machine learning** because NumPy is commonly used to work with numerical data.

---

## 🏁 Conclusion

This project helped me understand the fundamentals of NumPy through hands-on practice. By using different NumPy functions and attributes, I learned how numerical data can be created, organized, searched, and manipulated efficiently.

This project provides a foundation for learning more advanced Python topics such as **Pandas, Matplotlib, data analysis, and machine learning**.
