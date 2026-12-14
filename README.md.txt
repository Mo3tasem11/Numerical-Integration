# Numerical Integration (EEN 271, Topic 7)

Team: **Numerical Analysts**

A Python program that works through every example in the lecture notes on numerical integration and prints the values the notes arrive at. It uses only the Python standard library.

## Run

```
python numerical_integration.py
```

Python 3.8 or newer. No packages to install. Expected output is in [docs/sample_output.txt](docs/sample_output.txt).

## What it covers (same order and notation as the notes)

| # | Topic | Example | Result |
|---|-------|---------|--------|
| 1 | Upper and lower sums | integral of x^2 on [0,1], n = 4 | L = 14/64, U = 30/64, (L+U)/2 = 11/32, error < 1/8 |
| 2 | Trapezoidal method | velocity table, t = 0..3 | D = 29 |
| 3 | Trapezoidal error | integral of sin x on [0, pi], 5 decimals | h <= 0.00437, n = 719 |
| 4 | Trapezoidal method | table, x = 1.0..3.0, h = 0.5 | I = 5.9 |
| 5 | Recursive trapezoid | sin x on [0, pi/2] | R(0,0)..R(3,0) = 0.785398, 0.948059, 0.987116, 0.996785; estimated error 0.009669 |
| 6 | Romberg | x^2 on [0,1] | 1/2; 3/8, 1/3; 11/32, 1/3, 1/3 |
| 7 | Gauss quadrature | nodes -1, 0, 1 on [-2, 2] | weights 8/3, -4/3, 8/3; x^2 gives 16/3, x^3 gives 0 |
| 8 | Improper integral | integral of 1/x^2 on [1, infinity) | 1 |

## Functions

- `lower_upper_sums(f, a, b, n)` returns L and U.
- `trapezoid_table(xs, fs)` trapezoid rule for tabulated data, any spacing.
- `trapezoid_equal(fs, h)` equal spacing form h[1/2(f0+fn) + sum of inner f].
- `trapezoid_intervals(max_abs_f2, a, b, tol)` number of intervals from the error bound.
- `recursive_trapezoid(f, a, b, N)` the column R(n,0).
- `romberg(f, a, b, N)` the full table R(n,m); n is the row, m is the column.
- `lagrange_weights(nodes, a, b)` weights c_i = integral of the Lagrange polynomial l_i.
- `improper_to_finite(f, a, b)` substitution x = 1/t, for ab > 0.

## Formulas

- Trapezoid, equal spacing: I = h [ 1/2 (f(x0) + f(xn)) + sum_{i=1}^{n-1} f(xi) ]
- Error: |Error| <= (b - a)/12 * h^2 * max|f''(x)|
- Recursive trapezoid: R(0,0) = (b-a)/2 [f(a) + f(b)]; R(n,0) = 1/2 R(n-1,0) + h sum_{k=1}^{2^(n-1)} f(a + (2k-1)h), h = (b-a)/2^n
- Romberg: R(n,m) = 1/(4^m - 1) [ 4^m R(n,m-1) - R(n-1,m-1) ]
- Gauss quadrature: integral of f is about sum c_i f(x_i), with c_i = integral of l_i(x) dx
- Improper: integral from a to b of f(x) dx = integral from 1/b to 1/a of (1/t^2) f(1/t) dt

## Files

- `numerical_integration.py` the program
- `slides/` presentation (PDF and PPTX)
- `docs/Worked_Solutions.pdf` every example, step by step
- `docs/sample_output.txt` program output

Based on the lecture notes EEN 271, Topic 07.
