# Numerical Methods in Python

A collection of numerical methods implementations developed as labs at the subject of numerical methods in physics.

---

## Overview

This repository contains Python implementations of classical numerical methods with analysis of accuracy, stability, and computational complexity. All implementations include comparison with exact (analytical) solutions and visual results.

---

## Projects

### Lab 1. Thomas Algorithm (Tridiagonal Matrix Algorithm)
**File:** `lab1_thomas_algorithm/Lab1_Sinkevich.ipynb`

Implementation of the **Thomas algorithm** (also known as TDMA — Tridiagonal Matrix Algorithm) for solving tridiagonal systems of linear equations `Ax = f`.

**Key features:**
- Custom implementation from scratch using NumPy
- Comparison with exact analytical solution
- **Error analysis**: max absolute error measured across different matrix sizes
- **Performance benchmarking**: execution time vs. matrix size `n ∈ [100, 40000]`
- Visualization of time and error dependence on `n`

**Libraries:** `numpy`, `matplotlib`, `time`

---

### Lab 2.Numerical Methods for Solving Nonlinear Equations
**File:** `lab2_thomas_variant4/lab2_Sinkevich_variant4.ipynb`

**Implemented methods:**
- Bisection method
- Simple iteration method
- Newton's method

**Libraries:** `numpy`, `scipy`, `matplotlib`

---

### Lab 3. Numerical Integration
**File:** `lab3_integration/Lab_3_Sinkevich_2zadaniya.ipynb`

Numerical computation of a definite integral using three classical quadrature rules, with convergence analysis via Richardson extrapolation.

**Equation:** `I = ∫₀^π (x·sin(x + 1) / cos²(x)) dx`

**Key features:**
- **Midpoint rule** (rectangular method)
- **Trapezoidal rule**
- **Simpson's rule**
- **Richardson extrapolation** for automatic step refinement until `|R| < ε = 10⁻⁶`
- **Order of convergence analysis**: log-log plot of error vs. step size `h`
- **Gauss quadrature** (5-point formula) for comparison

**Results:** All three methods converge to `I ≈ 2.46740110`. Simpson's rule reaches required accuracy at `n=40`, while midpoint/trapezoid rules need `n=1280`.

**Libraries:** `numpy`, `matplotlib`

---

### Lab 4.Numerical Methods for Solving ODEs

**Objective and Outcomes:** Implementation of two numerical methods—the Euler method (explicit, first-order accuracy) and
the fourth-order Runge-Kutta method—and their application to a harmonic oscillator. 
The Kapitsa equation—which describes the "Kapitsa pendulum"—is also considered.
**File:** `lab4_/Lab_4_Sinkevich_2zadaniya.ipynb`

**Libraries:** `numpy`, `scipy`, `matplotlib`

---

### Lab 5 — Bessel Equation (Boundary Value Problem)
**File:** `lab5_bessel_equation/Lab_5_Sinkevich.ipynb`

Numerical solution of the **Bessel differential equation** boundary value problem using the finite difference method.

**Equation:** `x²u'' + xu' + (x² - ν²)u = 0`,  `u(a) = 1`, `u(b) = 0`

**Key features:**
- Reduction to Sturm–Liouville form: `-(xu')' + (ν²/x)u = xu`
- Discretization via finite differences → tridiagonal system
- Solution via `numpy.linalg.solve`
- Comparison with analytical Bessel function `scipy.special.jn`
- Visualization of numerical vs. analytical solution

**Libraries:** `numpy`, `scipy`, `matplotlib`

---

### Lab 6 — Heat Equation (Explicit & Implicit Schemes)
**File:** `lab6_heat_equation/Lab_6_Sinkekvich.ipynb`

Numerical solution of the **1D heat equation** using explicit and weighted implicit finite difference schemes.

**Equation:** `∂u/∂t = ∂²u/∂x²`,  `u(0,t) = u(1,t) = 0`,  `u(x,0) = sin(πx)`

**Exact solution:** `U(x,t) = e^(−π²t) sin(πx)`

**Key features:**
- **Explicit scheme** — conditionally stable, requires `r = Δt/Δx² ≤ 0.5`
- **Demonstration of instability** when `r > 0.5` (overflow shown)
- **Implicit weighted scheme** with parameter `σ ∈ [0, 1]`:
  - `σ = 0` — fully explicit
  - `σ = 0.5` — Crank-Nicolson (optimal accuracy)
  - `σ = 1` — fully implicit
- **Heatmap** of max error `|u - u_exact|` vs. `(Nx, σ)` space
- Uses `scipy.linalg.solve_banded` for efficient tridiagonal solve

**Results:** Optimal scheme is `σ = 0.5` (Crank-Nicolson) with `Nx = 71`, achieving max error `≈ 6.9 × 10⁻⁸`.

**Libraries:** `numpy`, `scipy`, `matplotlib`

---

### Lab 7 — Wave Equation (Explicit & Implicit Schemes)
**File:** `lab7_wave_equation/lab7_Sinkevich.ipynb`

Numerical solution of the **1D wave equation** using two finite difference schemes.

**Equation:** `(1/c²) · ∂²u/∂t² = ∂²u/∂x²`

**Key features:**
- **Explicit scheme** — simple but conditionally stable
- **Implicit scheme (Crank-Nicolson, σ=0.25)** — unconditionally stable
- **Stability analysis**: Courant condition `r = c·Δt/Δx ≤ 1`
- Demonstration of instability when Courant condition is violated (`r > 1`)
- Comparison of both schemes at `t = 1.0`
- Tridiagonal solver via `scipy.linalg.solve_banded`

**Libraries:** `numpy`, `scipy`, `matplotlib`

---

## ⚙️ Requirements

```bash
pip install numpy scipy matplotlib jupyter
```

Or install from `requirements.txt`:
```bash
pip install -r requirements.txt
```


## Tech Stack

| Python 3 | Main language |
| NumPy | Matrix operations & linear algebra |
| SciPy | Special functions, banded solvers, Bessel functions |
| Matplotlib | Visualization & plotting |
| Jupyter Notebook | Interactive environment |

---

## Topics Covered

- Tridiagonal matrix systems (Thomas algorithm)
- Numerical integration (Midpoint, Trapezoidal, Simpson, Gauss quadrature)
- Richardson extrapolation & convergence analysis
- Boundary value problems (BVP)
- Bessel differential equation & Sturm–Liouville form
- Finite difference methods (FDM) for PDEs
- Heat equation (parabolic PDE): explicit & implicit schemes
- Wave equation (hyperbolic PDE): explicit & implicit schemes
- Von Neumann stability analysis & Courant condition
- Crank-Nicolson method

