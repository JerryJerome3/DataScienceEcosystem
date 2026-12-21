# King County House Price Analysis

**How much better can a simple regression model do than guessing the average sale price?** On 4,323 held-out sales, linear regression and Ridge cut mean absolute error from **$240K to about $133K** (44%). They performed almost identically. Neither is a current home valuation tool.

[View the notebook](RealEstate.ipynb) · [Run in Google Colab](https://colab.research.google.com/github/JerryJerome3/DataScienceEcosystem/blob/main/RealEstate.ipynb)

![Two panels showing Ridge estimates against actual sale prices and mean absolute error of about $240K for the baseline versus $133K for either regression.](assets/king-county-test-results.png)

## What the data showed

- **21,613 sales** in King County, Washington, from May 2014 through May 2015. The median sale price was **$450,000**.
- **Living area** and **construction/design grade** were positively correlated with price (Pearson *r* = 0.70 and 0.67, respectively).
- The **163 waterfront sales** had a median of **$1.40M**, versus **$450K** for other sales. This is an unadjusted comparison, not evidence that waterfront access caused the difference.

## Model comparison

| Model | Test MAE ↓ | Test RMSE ↓ | Test R² ↑ |
| --- | ---: | ---: | ---: |
| Training-mean baseline | $239,999 | $388,987 | −0.001 |
| Linear regression | $133,270 | $219,425 | 0.6815 |
| Ridge regression | $133,257 | $219,432 | 0.6815 |

The notebook used a random 80/20 train/test split with seed 42 (17,290 training rows and 4,323 test rows). Median imputation was fitted on training data inside each pipeline; Ridge also standardized features. Five-fold cross-validation for the fixed Ridge model on the training split averaged **0.672 R²** (standard deviation 0.016). Ridge had slightly lower test MAE; linear regression had slightly lower RMSE. The differences are too small to favor one based on this split.

**Limitations:** Several high-priced homes were substantially underpredicted. The random split does not test future sales, and repeat sales may place the same property on both sides of the split. A time-based split, with repeat-sale checks and error reporting by price range, would be a better next test.

## Reproduce the analysis

Open the notebook in Colab and select **Runtime → Run all**, or run locally:

```sh
python -m pip install -r requirements-housing.txt jupyterlab
jupyter lab RealEstate.ipynb
```

The notebook downloads the [IBM Skills Network course dataset](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork/labs/FinalModule_Coursera/data/kc_house_data_NaN.csv). The dataset is kept at the source, not republished in this repository. Python, pandas, scikit-learn, Matplotlib and Seaborn were used for data cleaning, exploration, regression and error analysis.

## Other coursework

- [DataScienceEcosystem.ipynb](DataScienceEcosystem.ipynb): introductory Python and data science exercise.
- [Jupyter_Notebook-2.ipynb](Jupyter_Notebook-2.ipynb): archived version of the introductory exercise, not a separate project.

**Jerry Jerome** · IBM Data Science coursework, expanded into a portfolio case study.
