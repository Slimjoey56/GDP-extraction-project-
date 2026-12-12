# Top 10 Economies: GDP Data Extraction

**An extract-and-transform exercise that pulls the world GDP table from an archived Wikipedia page, converts the values from millions to billions of US dollars and exports the 10 largest economies to CSV.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![IBM Data Science](https://img.shields.io/badge/IBM-Data%20Science%20Certificate-052FAD?logo=ibm&logoColor=white)

## Scenario

As a junior data engineer for a company planning international expansion, produce a list of the 10 largest economies ranked by GDP in billions of US dollars, rounded to two decimal places, as reported by the IMF.

## Steps

1. Read every HTML table from a **fixed archive.org snapshot** of Wikipedia's *List of countries by GDP (nominal)* with `pandas.read_html`, so the result can be reproduced.
2. Keep the country and IMF GDP columns for the top 10 rows and rename the headers.
3. Convert the GDP values to integers, divide by 1,000 (millions to billions) and round with `numpy.round`.
4. Export to `Largest_economies.csv`.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Data_Extraction.ipynb
```

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
