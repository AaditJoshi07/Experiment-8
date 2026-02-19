
---

## Aim

To understand and implement the syntax and logic of `for` loops in Python through various practical examples, including sequences, mathematical calculations, nested loops for matrices, and pattern generation.

---

## Theory

The **`for` loop** in Python is used for iterating over a sequence (such as a list, tuple, dictionary, set, or string) or a range of numbers. Unlike other languages, Python’s `for` loop acts more like an iterator method.

* **`range()` Function:** Generates a sequence of numbers. It can take three parameters: `start` (inclusive), `stop` (exclusive), and `step` (increment/decrement).
* **Nested Loops:** A loop inside another loop. The "inner loop" will be executed one time for each iteration of the "outer loop." This is essential for handling multi-dimensional data like matrices.
* **Loop Control Statements:** The `break` statement is used to exit the loop prematurely, while the `else` block in a loop (as seen in your prime number code) executes only if the loop was **not** terminated by a `break`.

---

## Algorithms

### 1. Basic Iteration (1 to 5 and Odd Numbers)

1. Initialize the loop using the `range()` function.
2. Define the start, stop, and step values.
3. In each iteration, print the current value of the iterator variable.

### 2. Sum of first N numbers

1. Take input  from the user and convert it to an integer.
2. Initialize a variable `total` to 0.
3. Iterate from 1 to  (using `range(1, n+1)`).
4. Add the current value of the iterator to `total`.
5. After the loop ends, print the `total`.

### 3. Matrix Display & Multiplication

1. **Display:** Use a nested loop where the outer loop iterates through rows and the inner loop iterates through columns to print elements side-by-side.
2. **Multiplication:** * Initialize a Result matrix with zeros.
* Use three nested loops:  (rows of A),  (columns of B), and  (common dimension).
* Calculate .



### 4. Prime Numbers in a Range

1. Iterate through numbers from 2 to 49.
2. For each number, start a second loop to check for divisors from 2 up to that number.
3. If a divisor is found (`num % i == 0`), `break` the inner loop.
4. If no divisor is found (loop finishes naturally), print the number.

### 5. Pattern Generation (Inverted Triangle and Pyramid)

1. **Inverted:** Loop from 5 down to 1 and print the character `*` multiplied by the iterator value.
2. **Pyramid:** * Loop from 1 to 5.
* In each row, print spaces equal to `(total_rows - current_row)`.
* Concatenate and print the `*` character (with a space) multiplied by the current row index.



---

## Conclusion

This experiment successfully demonstrates that `for` loops are a powerful tool for automating repetitive tasks and handling complex data structures in Python. By mastering `range()` and nested logic, one can efficiently solve mathematical problems and manipulate multi-dimensional arrays.

---

