# Error Function Approximation in Java

## Overview

This project was created for **Math-CS-143C Project 2** in Spring 2022. The assignment focuses on approximating values of the error function:

```text
erf(x) = (2 / sqrt(pi)) * integral from 0 to x of e^(-t^2) dt
```

The project compares multiple numerical approximation methods for estimating `erf(1/3)`:

1. Maclaurin series approximation
2. Linear interpolation
3. Fifth-degree interpolating polynomial using Newton’s Divided Difference Method

The Java portion of the project implements the Maclaurin series calculation and allows the user to enter an `x` value and the number of terms to include in the approximation.

## Assignment Goals

The original project required the following tasks:

* Write a Java program that computes the Maclaurin series for `erf(x)`.
* Use the program to calculate `erf(x)` values for `x = 0, 0.2, 0.4, 0.6, 0.8, 1.0` using 8 terms.
* Approximate `erf(1/3)` using linear interpolation.
* Construct a fifth-degree interpolating polynomial using Newton’s Divided Difference Method.
* Evaluate the fifth-degree polynomial at `x = 1/3`.
* Compare the Maclaurin series, linear interpolation, and polynomial interpolation results.

## Files

| File                   | Description                                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| `Project2.java`        | Main driver program. It accepts user input for `x` and number of terms, then calls the calculation class. |
| `MaclaurinSeries.java` | Helper class that calculates the Maclaurin-series-style approximation for `erf(x)`.                       |

## How the Program Works

`Project2.java` asks the user for two inputs:

```text
Enter x value:
Enter terms:
```

It then creates a `MaclaurinSeries` object and calls `doCalculation()`.

`MaclaurinSeries.java` calculates the finite series:

```text
sum from k = 0 to terms - 1 of:
(2^k * x^(2k + 1)) / (1 * 3 * 5 * ... * (2k + 1))
```

Then it multiplies the sum by:

```text
(2 / sqrt(pi)) * e^(-x^2)
```

This produces an approximation of `erf(x)`.

## Sample Values

Using 8 terms, the program approximates the error function at the following points:

|   x | erf(x) approximation |
| --: | -------------------: |
| 0.0 |              0.00000 |
| 0.2 |              0.22270 |
| 0.4 |              0.42839 |
| 0.6 |              0.60386 |
| 0.8 |              0.74210 |
| 1.0 |              0.84270 |

## Approximation of erf(1/3)

### Linear Interpolation

Using the nearby table points `x = 0.2` and `x = 0.4`, linear interpolation gives approximately:

```text
erf(1/3) ≈ 0.35920
```

### Newton’s Divided Difference Interpolation

Using all six table points, the fifth-degree interpolating polynomial gives approximately:

```text
erf(1/3) ≈ 0.36266
```

### Maclaurin Series

Using the Java Maclaurin series program with 8 terms gives approximately:

```text
erf(1/3) ≈ 0.36265
```

## Result Comparison

| Method                  | Approximation of erf(1/3) | Comment                                                                                                |
| ----------------------- | ------------------------: | ------------------------------------------------------------------------------------------------------ |
| Linear Interpolation    |                   0.35920 | Least accurate because it uses only two nearby points and assumes the function is linear between them. |
| Fifth-Degree Polynomial |                   0.36266 | More accurate because it uses all six data points.                                                     |
| Maclaurin Series        |                   0.36265 | Most directly approximates the error function formula and gives a very accurate result with 8 terms.   |

## How to Run

Compile the Java files:

```bash
javac Project2.java MaclaurinSeries.java
```

Run the program:

```bash
java Project2
```

Example input:

```text
Enter x value:
0.3333333333
Enter terms:
8
```

## Key Concepts Demonstrated

* Java programming fundamentals
* Object-oriented programming with classes and constructors
* User input using `Scanner`
* Numerical approximation
* Maclaurin series approximation
* Linear interpolation
* Newton’s Divided Difference Method
* Error analysis and comparison between approximation methods

## Possible Improvements

* Format output to exactly 5 decimal places using `System.out.printf()`.
* Rename `Project2.java` to `ErrorFunctionApproximation.java` for clarity.
* Add a method that automatically prints the full table for `x = 0, 0.2, ..., 1.0`.
* Add the Newton’s Divided Difference interpolation directly into the Java program.
* Add error comparison against Java or library-based reference values.

## Project Summary

This project demonstrates how Java can be used to approximate a mathematical function using numerical methods. It combines programming, calculus, interpolation, and error comparison to estimate values of the error function. The project shows the difference between a simple two-point interpolation method and more accurate methods such as Maclaurin series approximation and fifth-degree polynomial interpolation.
