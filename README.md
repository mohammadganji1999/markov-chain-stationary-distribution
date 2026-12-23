# Markov Chain Stationary Distribution Calculator

A MATLAB GUI application for calculating the stationary probability distribution of a finite Markov chain using a non-normalized transition matrix.

## Overview

This project provides a graphical application developed in MATLAB App Designer to calculate the stationary distribution of a finite Markov chain.

The user can enter a square, non-negative matrix. The application automatically normalizes each row to obtain a transition probability matrix and then calculates the stationary probability vector by solving a system of linear equations.

## Features

- Input of square, non-negative matrices.
- Automatic row-wise normalization of the input matrix.
- Calculation of the stationary probability distribution.
- Numerical solution using linear algebra.
- Input validation and error handling.
- Interactive graphical user interface developed with MATLAB App Designer.

## Mathematical Formulation

Let \(Q\) be the input matrix. The application first normalizes each row to construct the transition probability matrix \(P\):

$$
P_{ij} = \frac{Q_{ij}}{\sum_{j=1}^{n} Q_{ij}}
$$

The stationary probability distribution is represented by the row vector \(p_{\infty}\) and satisfies:

$$
p_{\infty} = p_{\infty}P
$$

subject to the normalization constraint:

$$
\sum_{i=1}^{n} p_i = 1
$$

The stationary distribution is calculated by solving the corresponding system of linear equations.

## Example

Consider the following input matrix:

$$
Q =
\begin{bmatrix}
1 & 3 \\
2 & 8
\end{bmatrix}
$$

After row-wise normalization, the transition probability matrix becomes:

$$
P =
\begin{bmatrix}
0.25 & 0.75 \\
0.20 & 0.80
\end{bmatrix}
$$

The resulting stationary probability distribution is:

$$
p_{\infty} =
\begin{bmatrix}
0.21053 & 0.78947
\end{bmatrix}
$$

## Technologies

- MATLAB
- MATLAB App Designer
- Linear Algebra
- Probability Theory
- Markov Chains

## How to Run

1. Clone or download this repository.
2. Open the `.mlapp` file in MATLAB App Designer.
3. Run the application.
4. Enter a square, non-negative matrix in MATLAB matrix format.

   Example: `[1 3; 2 8]`

5. Click **RECALCULATE** to calculate the stationary distribution.
6. The resulting probability vector will be displayed in the application.

## Error Handling

The application checks the input matrix for common errors, including:

- Empty or invalid input.
- Non-square matrices.
- Negative or non-finite entries.
- Rows with zero sums.
- Singular or ill-conditioned systems.

## Project Structure

- `app1.mlapp` – MATLAB GUI application.
- `README.md` – Project documentation.
- `Report.pdf` – Project report.

## Author

Mohammad Ganji


<img width="787" height="612" alt="image" src="https://github.com/user-attachments/assets/f2d56b9a-eb2d-4864-8dd4-6a64496036a5" />


