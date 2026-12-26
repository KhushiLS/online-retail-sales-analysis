# Online Retail Sales Analysis

A beginner data analysis project using Python, pandas and Matplotlib to investigate monthly transaction patterns, leading product codes and countries, and negative transaction values.

## Data

Source: [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail).
The workbook contains 541,909 invoice-line records and eight columns. The analysis uses December 2010 through November 2011; December 2011 is excluded because recording ends on 9 December. The raw workbook is not included in this repository.

## Questions

1. How does positive transaction value vary by month?
2. Which retained product codes and countries contribute most positive value?
3. How much do selected negative entries reduce the positive total?

## Methods

- Inspected missing values, quantities, prices, invoice lines and date coverage.
- Retained missing customer IDs for eligible transaction totals without inventing identities.
- Separated zero-price and negative-price records.
- Retained repeated rows in the main results and compared monthly totals with repeats counted once.
- Excluded identified charge or unclear codes from product/country calculations: POST, C2, DOT, M, m, BANK CHARGES, 23444 and D.
- Calculated line value as Quantity multiplied by UnitPrice.

## Findings from saved notebook outputs

- November 2011 has the highest monthly positive transaction value; February has the lowest. November is 30.69% above October. These monthly totals include non-product charges.
- Counting exact repeats once reduces monthly positive totals by approximately 0.16%–0.37% without changing the highest and lowest months.
- Among retained product codes, 22423 (REGENCY CAKESTAND 3 TIER) ranks first at 168,477.87.
- The UK accounts for 84.70% of retained positive product value; the Netherlands and EIRE follow.
- Retained positive value: 9,680,453.47; negative value: -520,386.48; combined value: 9,160,066.99.
- The magnitude of selected negative entries is 5.38% of positive value. This is not a profit-loss or confirmed refund rate.

## Run the notebook

1. Download and extract the workbook from the UCI dataset page.
2. Place `Online Retail.xlsx` in `data/`.
3. Install Python dependencies: `python -m pip install -r requirements.txt`.
4. Start Jupyter: `jupyter lab`.
5. Open `online-retail-sales-analysis.ipynb` and run cells from top to bottom.

The notebook also supports the original attached Kaggle dataset path. Saved outputs are included for reading without execution. The local packaging changes were syntax-checked; they have not yet been executed end to end.

## Limitations

- Identical rows may be legitimate repeated lines; their origin is unknown.
- The working exclusion list is based on inspected descriptions and may not classify every remaining code correctly.
- Negative entries are not all proven physical returns or cash refunds.
- Monthly totals and product/country totals use different charge exclusions, as described above.
- Date endpoints do not prove complete coverage of every trading day.
- Multiple descriptions exist for code 22502; rankings use codes rather than treating every description as a separate product.
- Results describe this dataset and period; they do not establish profit, causes or future performance.

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter/Kaggle and openpyxl.
