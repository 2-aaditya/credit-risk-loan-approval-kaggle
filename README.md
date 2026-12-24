# Credit Risk — Loan Approval (Kaggle)

🏆 **Kaggle Rank 2 — Score 0.96042**

A credit-risk / loan-approval modelling project built for a Kaggle competition, combining gradient-boosting models into a validated blend.

| Result | Score |
| --- | --- |
| Kaggle leaderboard | **Rank 2 — 0.96042** |
| Cross-validation (blend) | **0.957165** |

## Problem

Lenders need to decide which loan applications to approve while keeping default risk under control. Approving too freely increases credit losses; being too conservative rejects good customers and slows growth.

This project frames loan approval as a supervised classification problem: predict the probability that an applicant is a good credit risk (will repay / should be approved) from applicant and loan attributes, so applications can be ranked and thresholded by risk.

## Features

Feature groups used to describe each application typically include:

- **Applicant profile** — age, employment / occupation, education, marital / family status
- **Income & affordability** — income, loan amount, loan term, instalment burden relative to income
- **Credit history** — past defaults, existing credit lines, repayment behaviour, credit score / bureau attributes where available
- **Loan characteristics** — purpose, interest rate, loan grade / type
- **Engineered features** — ratios such as loan-to-income and instalment-to-income, age/employment groupings, and categorical encodings for tree models

Preprocessing included handling missing values, encoding categorical variables, and creating ratio/interaction features that help tree-based models capture affordability and risk patterns.

## Approach

- **Models:** LightGBM and XGBoost gradient-boosting classifiers
- **Validation:** cross-validation to estimate out-of-sample performance and tune the blend
- **Blend:** LightGBM/XGBoost blend achieving **CV 0.957165**
- **Leaderboard:** Kaggle **Rank 2 with 0.96042**

Blending two strong, differently-regularised boosting models reduced variance versus either model alone and improved ranking quality on unseen applicants.

## Business use

- **Faster, more consistent approvals** — score every application the same way, in seconds
- **Risk-based decisions** — approve, decline, or route to manual review based on predicted risk bands
- **Better portfolio quality** — prioritise applicants most likely to repay and limit exposure to likely defaults
- **Pricing & limits** — use risk scores to inform interest rates, loan amounts and terms
- **Explainability for teams** — feature importance helps credit and business teams understand what drives approvals

## Tech stack

`Python` · `LightGBM` · `XGBoost` · `SQL` · `Tableau`

## Author

**Aaditya Sharma** — IT Business Development Specialist / Tech Consultant, MBA (Data Science, AI & Marketing), Mohali, India.

🔗 [LinkedIn](https://www.linkedin.com/in/aaditya-sharma-bde1) · [GitHub profile](https://github.com/2-aaditya)
