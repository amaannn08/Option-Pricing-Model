# Option Pricing Models

A comprehensive collection of Option Pricing Models implemented in Python. This repository includes interactive Streamlit dashboards for visualizing option prices and Greeks using various methods such as Black-Scholes, Binomial Trees, and Monte Carlo Simulations.

## Features

- **Black-Scholes Model**: 
  - Calculates European option prices.
  - Computes Greeks (Delta, Gamma, Vega, Theta, Rho).
  - Visualization of Option Price vs. Stock Price and Volatility.

- **Binomial Model**:
  - Supports both **European** and **American** option pricing.
  - Visualizes the Binomial Tree (for small steps).
  - Compare Binomial prices with Black-Scholes prices.

- **Monte Carlo Simulations**:
  - Simulates future stock price paths.
  - Estimates option prices for European and American options (using LSM).
  - Interactive plots of simulated price paths.

## Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/amaannn08/Option-Pricing-Model.git
    cd Option-Pricing-Model
    ```

2.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

This project contains multiple Streamlit applications. You can run them individually:

### 1. Combined Binomial + Black-Scholes Dashboard
This is the most comprehensive dashboard.
```bash
streamlit run combined_binomial_bsm.py
```

### 2. Monte Carlo Simulation
Run the Monte Carlo simulation dashboard:
```bash
streamlit run monte_st.py
```

### 3. Basic Binomial Model
Run the standalone Binomial model:
```bash
streamlit run binomial.py
```

### 4. Single Step Model
Run the simple single-step model:
```bash
streamlit run single_step_model.py
```

## Project Structure

- `combined_binomial_bsm.py`: Main dashboard integrating Binomial and Black-Scholes models.
- `monte_st.py`: Streamlit interface for Monte Carlo simulations.
- `monte_carlo_sim.py`: Core logic for Monte Carlo simulations.
- `binomial.py`: Standalone Binomial model implementation.
- `binomial_optimized.py`: Optimized version of the Binomial model logic.
- `single_step_model.py`: Simple single-step binomial model for educational purposes.
- `requirements.txt`: List of Python dependencies.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
