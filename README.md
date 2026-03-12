# Demand Forecasting Analysis: Tech-Gadget E-Commerce

## Project Overview
This project evaluates two architectural approaches for predicting weekly sales demand for a tech-gadget retailer across 44 Stock Keeping Units (SKUs). 

### Modeling Approaches
1.  **Centralized (Global):** A single model trained on all pooled SKU data.
    $$weekly\_sales = \beta_{0} + \beta_{price}X_{price} + \dots + \beta_{vendor10}X_{vendor10} + \epsilon$$
2.  **Decentralized (Local):** 44 independent regressions, one for each SKU.
    $$weekly\_sales_{i} = \beta_{price,i}X_{price,i} + \dots + \epsilon_{i}$$

## Results Summary

| Metric | SKU# 11 (Baseline) | Centralized | Decentralized |
| :--- | :--- | :--- | :--- |
| **Out-of-Sample $R^2$** | -0.201 | **0.089** | -0.201 |
| **Out-of-Sample MSE** | 3,191.06 | **23,439.02** | 28,247.90 |
| **Training Time (s)** | N/A | **0.0317** | 0.4678 |

## Key Insights
* **Performance:** The Centralized approach yielded a superior $R^2$, suggesting that cross-SKU patterns (like vendor effects) provide better predictive signals than isolated SKU histories.
* **Efficiency:** The Centralized model trained **14.7x faster** than the Decentralized approach.

---
*Developed as part of Data-580F: AI-Driven Decision Support Systems.*
