# Used Car Asking Price Analysis

Exploratory data analysis of Craigslist used-car advertisements. I examine how age, mileage, manufacturer, vehicle type and reported condition relate to asking prices. The notebook covers cleaning, feature engineering, visual comparisons and conclusions. It does not train a prediction model.

## Files

- [Projectcode.ipynb](Projectcode.ipynb): analysis notebook with saved tables, charts and conclusions.
- The approximately 1 GB CSV is stored separately.

## Dataset

- [Download the CSV used in this project: vehicles2.csv](https://drive.google.com/file/d/1ZeJyQmew7erS2bUjx0AVWble-O8rh2gR/view)
- [Kaggle dataset reference: Craigslist Cars and Trucks](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)

The file used here has **295,451 advertisements and 41 columns**. Each row is an advertisement; several rows may refer to the same vehicle. Prices are sellers' asking prices in USD, not completed transaction prices. Use the linked CSV to reproduce this analysis: other dataset versions may have different columns or results.

## How to run

1. Download `vehicles2.csv` using the Drive link above and put your own copy in the root of **My Drive**.
2. Open [Google Colab](https://colab.research.google.com/), choose **File → Open notebook → GitHub**, and paste `https://github.com/Vahagn2006/used-car-price-analysis`.
3. Open `Projectcode.ipynb`. Run the Drive-mount cell and authorize access to your own Drive.
4. Check the CSV path: `/content/drive/MyDrive/vehicles2.csv`. Change it if you saved the file in another folder.
5. Choose **Runtime → Run all** and wait for the tables and charts to finish.

The notebook uses Python, pandas, NumPy, Matplotlib and Seaborn. For local Jupyter, skip the Colab Drive-mount cell and use your local CSV path. The large CSV may require substantial memory.

## Analysis

1. Check missing values, data types, unusual prices and repeated listing IDs.
2. Remove empty columns and invalid or nonpositive prices.
3. Calculate approximate age from the posting year and model year.
4. Screen VIN formats and keep the latest advertisement in eligible repeated VIN groups.
5. Select prices from USD 500 to USD 100,000 and standardize categories.
6. Create age groups, cleaned mileage, approximate annual mileage and missing-value flags.
7. Compare prices using tables and charts and discuss limitations.

## Main findings

The selected dataset contains **202,765 advertisements** after cleaning and partial VIN deduplication. Its median asking price is **USD 11,000**; the middle 50% falls between **USD 5,995 and USD 19,995**.

- Partial VIN deduplication removes **79,105 advertisements**. Within the same price range, the median changes from **USD 12,995 to USD 11,000**.
- Median prices fall from **USD 27,000** at ages 0–5 to **USD 5,950** at ages 16–20. The older groups have a different vehicle mix.
- Within ages 6–10, the median falls from **USD 21,147** in the 0–50k odometer band to **USD 10,731** in the 150–200k band.
- Within ages 11–15, medians are **USD 8,850** for `excellent`, **USD 6,950** for `good` and **USD 3,500** for `fair` condition.

## Limitations

VIN deduplication is partial. Reposts without usable VINs may remain, and 495 repeated VIN groups were left unresolved. Results apply to the selected price range and listing source. Incorrect attributes and non-vehicle advertisements may remain. Reported condition is subjective and differs from legal title status; unexpectedly high prices in some `salvage` groups remain unresolved. Odometer units need confirmation for this file. The comparisons show associations, not causal effects.

A future prediction stage should prevent advertisements for the same vehicle from appearing in both training and test data.
