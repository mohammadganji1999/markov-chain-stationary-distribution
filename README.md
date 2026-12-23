# markov-chain-stationary-distribution
A MATLAB GUI application for calculating the stationary distribution of a finite Markov chain from a non-normalized transition matrix. The application normalizes the input matrix, solves the stationary probability equations, and displays the resulting probability vector.

## Overview

This project implements a MATLAB application for calculating the stationary probability distribution of a finite Markov chain.

The application accepts a square non-negative matrix as input, normalizes its rows to obtain a transition probability matrix, and calculates the stationary distribution by solving a system of linear equations.

## Features

- Input of non-normalized transition matrices.
- Automatic row-wise normalization.
- Calculation of the stationary probability distribution.
- Numerical solution of the stationary equations.
- Validation of input matrices and error handling.
- Graphical user interface developed using MATLAB App Designer.

## Mathematical Formulation

The stationary distribution satisfies:

\[
p_{\infty}=p_{\infty}P
\]

subject to:

\[
\sum_{i=1}^{n}p_i=1
\]

The application calculates the stationary probability vector by solving the corresponding linear system.

## Technologies

- MATLAB
- MATLAB App Designer
- Linear Algebra
- Markov Chains

## Example

Input matrix:

\[
Q=\begin{bmatrix}
1 & 3\\
2 & 8
\end{bmatrix}
\]

After row-wise normalization:

\[
P=\begin{bmatrix}
0.25 & 0.75\\
0.20 & 0.80
\end{bmatrix}
\]

Calculated stationary distribution:

\[
p_{\infty}=
\begin{bmatrix}
0.21053 & 0.78947
\end{bmatrix}
\]

## How to Run

1. Open the MATLAB application file (`.mlapp`) in MATLAB App Designer.
2. Run the application.
3. Enter a square non-negative matrix.
4. Click **RECALCULATE** to calculate the stationary distribution.

## Project Structure

- `app1.mlapp` – MATLAB GUI application.
- `README.md` – Project documentation.
- `Report.pdf` – Project report.


<img width="787" height="612" alt="image" src="https://github.com/user-attachments/assets/f2d56b9a-eb2d-4864-8dd4-6a64496036a5" />


