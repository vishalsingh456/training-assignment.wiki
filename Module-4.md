Functional programming is a programming paradigm that emphasizes the use of functions to solve problems. JavaScript is a popular language for functional programming due to its ability to support functions as first-class citizens. This means that functions can be assigned to variables, passed as arguments to other functions, and returned as values from functions.

### Features of Functional Programming in JavaScript

Functional programming in JavaScript is characterized by several key features:

1. Immutability: Functions should not modify their arguments or any other state outside of their own scope. Instead, they should return new data structures that represent the result of their computation.

2. Higher-Order Functions: Functions can take other functions as arguments or return functions as their results.

3. Pure Functions: Functions should have no side effects, meaning that they do not modify any external state and always return the same output for the same input.

4. Recursion: Functions can call themselves recursively to solve complex problems.

5. Function Composition: Functions can be combined together to form more complex functions.

### Examples of Functional Programming in JavaScript

Here are some examples of how functional programming can be used in JavaScript:

#### 1. Mapping and Filtering Arrays

The `map` and `filter` methods in JavaScript allow you to transform and filter arrays using functions. For example, to map an array of numbers to an array of their squares, you can use the following code:

```
const numbers = [1, 2, 3, 4, 5];
const squares = numbers.map(n => n * n);
```

To filter an array to include only even numbers, you can use the following code:

```
const evenNumbers = numbers.filter(n => n % 2 === 0);
```

#### 2. Higher-Order Functions

Higher-order functions are functions that take other functions as arguments or return functions as their results. For example, the `reduce` method can be used to compute the sum of an array of numbers:

```
const sum = numbers.reduce((acc, val) => acc + val, 0);
```

The `reduce` method takes a function that combines the elements of the array into a single value (`acc + val` in this case), as well as an initial value for the accumulator (`0` in this case).

#### 3. Recursion

Recursion is a technique where a function calls itself to solve a problem. For example, here's a recursive function that computes the factorial of a number:

```
function factorial(n) {
  if (n === 0) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}
```

This function calls itself with a smaller value of `n` until it reaches the base case (`n === 0`) and returns `1`.

### Conclusion

Functional programming in JavaScript is a powerful technique for solving problems in a concise and efficient manner. By focusing on the use of functions and immutable data structures, you can write code that is easier to reason about and less prone to bugs.