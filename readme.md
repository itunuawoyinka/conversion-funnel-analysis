
# Customer Conversion Funnel Analysis

## Overview
This project analyzes user behavior across an e-commerce conversion funnel to identify where users drop off and where conversion can be improved.

## Objective
The aim of this project is to evaluate user movement from visit to purchase and uncover insights that can support product and conversion optimization decisions.

## Tools Used
- Python
- pandas
- NumPy
- matplotlib
- Jupyter Notebook

## Dataset
The dataset was created for this project to simulate user activity across key funnel stages:
- Visited
- Viewed Product
- Added to Cart
- Purchased

It also includes segmentation variables such as:
- Device
- Traffic Source
- Visit Date

## Analysis Performed
- Funnel stage analysis
- Conversion rate calculation
- Drop-off analysis
- Device-level conversion analysis
- Traffic source conversion analysis

## Key Insights
- The largest drop-off occurs between product view and add-to-cart
- Desktop users convert at a higher rate than mobile users
- Conversion performance differs across traffic sources

## Recommendations
- Improve product page experience to increase add-to-cart rate
- Optimize the mobile user journey and checkout flow
- Focus acquisition efforts on higher-converting traffic sources

## Files
- `customer_conversion_funnel_analysis.ipynb` — full notebook analysis
- `funnel_data.csv` — dataset used for the project

## How to Run
1. Clone the repository
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib jupyter