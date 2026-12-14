# Meridian Ready-Mix: Concrete Strength Prediction

<img width="387" height="516" alt="image" src="https://github.com/user-attachments/assets/0fb4cf8f-3990-451c-8ae8-22e90275818b" />



 
# Meridian Ready-Mix: Concrete Strength Prediction

Supervised regression case study that predicts 28-day compressive strength from a concrete mix recipe alone, then uses the model to recommend a cheaper mix that still meets a target strength.

## Table of Contents
- [Problem](#problem)
- [Data](#data)
- [Approach](#approach)
- [Results](#results)
- [Recommendation](#recommendation)
- [Limitations](#limitations)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Next Steps](#next-steps)

## Problem

Concrete is certified by crushing a sample after 28 days of curing. To be safe, laboratories often add extra cement (the most expensive and carbon-intensive ingredient).  

- Under-strength → pour is rejected and broken out  
- Over-strength → money and carbon wasted on surplus cement  

The goal is to turn the 28-day laboratory wait into a same-day screen and propose lower-cost recipes that still reach the required strength (e.g. 40 MPa).

## Data

- Source: UCI Concrete Compressive Strength dataset (I-Cheng Yeh, 1998)  
- 1,030 laboratory tests, 9 columns, no missing values  
- Features: cement, slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate, age (days)  
- Target: compressive strength (MPa)

After cleaning: 25 exact duplicates removed → 1,005 rows; near-identical recipes grouped so they never appear in both train and test.

## Approach

1. **Explore** — Profile the data, handle duplicates and repeated mixes.  
2. **Engineer** — Domain-driven features from concrete science:  
   - Total binder (cement + slag + fly ash)  
   - Water-to-cement ratio  
   - Water-to-binder ratio  
   - Log of age (strength gains flatten over time)  
3. **Model** — Linear regression first, then tree ensembles (Random Forest, Gradient Boosting), all compared against a mean baseline on a group-aware split.  
4. **Recommend** — Search for the cheapest mix predicted to reach the target with a safety margin.

## Results

| Model                        | RMSE (MPa) | MAE (MPa) | R²   |
|-----------------------------|------------|-----------|------|
| Mean baseline               | 15.51      | 12.62     | –0.02|
| Linear (engineered features)| 7.74       | 6.16      | 0.75 |
| Gradient Boosting           | ~6.4       | ~4.6      | 0.83 |
| **Random Forest**           | **~6.2**   | **~4.5**  | **0.83–0.84** |

- Engineered features cut linear error substantially.  
- Random Forest performed best; tuning added almost nothing (remaining error is mostly lab noise).  
- Strongest predictors: water-to-binder ratio and log of age.

## Recommendation

Example recommended mix (predicted ~48–50 MPa at 28 days, with margin above the 40 MPa target):

- Lower cement, partial replacement with slag and fly ash  
- Estimated cost reduction of roughly 12–14% versus a typical passing mix (using assumed prices)  
- Cement content reduced by ~20%  

**Important**: This is a prediction, not proof. Recommended mixes must be crush-tested by the laboratory before any real pour. Prices used are assumptions and should be replaced with actual estimator prices.

## Limitations

- Model error ~6 MPa; safety margin required.  
- Optimiser tends to pick optimistic candidates.  
- Repeat lab tests of the same mix can vary substantially.  
- Workability and other practical constraints are not modelled.

## How to Run

1. Clone the repository.  
2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
