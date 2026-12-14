# Lab 2: Should we call the patient?

**Amirtay Alimargulan, MCS-2401**

## The idea

A hospital is sending a diabetes patient home. Some patients come back within 30 days, and that costs around $15,000. Before discharge the team can:

- just send them home (free)
- have a nurse call them ($60)
- book an early doctor visit ($250)

The question is which option to pick for each patient.

## How it works

1. **Guess the risk.** A model (Random Forest) looks at age, diagnoses, tests, meds and past visits, and gives the chance `p` that the patient comes back.
2. **Pick the cheapest option on average.** For each option we compute `expected cost = action cost + 15000 * p * effect`, then choose the smallest. This is the Maximum Expected Utility rule.

In practice that comes down to:

- risk below 8%: send home
- risk 8% to 12.7%: call
- risk above 12.7%: book a visit

This beats "send everyone home" by about $51 per patient.

## Files

- `Lab2_MEU.ipynb` is the notebook. Open it in Google Colab and press Runtime → Run all. It downloads the data by itself.
- `Lab2_Amirtay_Alimargulan.pdf` is the same notebook as a PDF.

## Data

Diabetes 130-US Hospitals dataset (UCI), about 100k hospital stays from 1999 to 2008.

## Caveats

The risk model is only moderately accurate (AUC around 0.67). The data is old. How much a call or a visit actually helps is taken from published studies, not measured here.
