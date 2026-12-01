# CMP6202 - Fashion Demand Forecasting

## About My Project

For this coursework I used machine learning to predict weekly fashion product demand using previous sales data.

I trained and compared three regression models to see which could make the most accurate predictions. I completed the project using Python in Google Colab.

## Dataset

I used the Global Fashion Retail Stores Dataset by Ric Gomes from Kaggle.

Dataset link: https://www.kaggle.com/datasets/ricgomes/global-fashion-retail-stores-dataset

**Licence:** CC BY 4.0

I used two files from the dataset:
- `transactions.csv`
- `products.csv`

I cleaned the transaction data and grouped the sales into weekly demand for each store, product category and subcategory.

## How to Run the Notebook

1. Download `CMP6202_Fashion_Demand_Final.ipynb` from this GitHub repository.
2. Open the notebook in Google Colab.
3. Download the Global Fashion Retail Stores Dataset from the Kaggle link above.
4. In Google Drive, create a folder called `CMP6202_Fashion_Project` inside My Drive.
5. Upload `transactions.csv` and `products.csv` into that folder.
6. Run the notebook cells from the beginning. When Google Colab asks for permission to access your Google Drive allow it access so it's able load the dataset files.

The notebook uses Python with libraries including pandas, NumPy, Matplotlib, Seaborn and scikit-learn. These are normally available in Google Colab.

Some cells, especially Random Forest training and hyperparameter tuning, may take longer to run because the dataset is quite large.

## Files in This Repository

- `CMP6202_Fashion_Demand_Final.ipynb` - Contains the data preparation, feature engineering, analysis, model training and evaluation.
- `README.md` - Explains the project and how to run the notebook.

## Limitations

The dataset is synthetic, so the results might not fully reflect real fashion retail demand. The models also use recorded sales and don't include factors such as stock availability or promotions.
