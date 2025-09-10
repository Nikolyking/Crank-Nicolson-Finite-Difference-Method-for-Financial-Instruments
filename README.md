# Advanced Methods: PDE Pricing of Coupon Bonds and American Options

This project implements Crank–Nicolson finite-difference methods to price a coupon-bearing bond under a one-factor short-rate model and an American put option on that bond.

- Bond PDE: solves for B(r,t;T) with continuous coupon C e^{-α t}
- American Put: solves for V(r,t) with early exercise via a penalty method

The main work is in the notebook `main.ipynb`, which includes:
- A math overview with equations
- Discretization details and boundary conditions
- Parameter studies, convergence checks, and plots

## Install

Python 3.9+ recommended.

```
pip install -r requirements.txt
```

## Run

Open `main.ipynb` in Jupyter or VS Code and run cells top-to-bottom. The notebook creates figures comparing boundary conditions and showing convergence trends.

## Notes

- Far boundary at r_max and the choice of boundary condition (Dirichlet vs Neumann) affect accuracy. The notebook compares both and explores r_max sensitivity.
- The short-rate model is a generalized form with diffusion ∝ r^{2β} and a time-dependent mean reversion level θ e^{μ t}.