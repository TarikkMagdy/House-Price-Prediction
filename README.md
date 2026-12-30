# California house price prediction

Predicts the median house value of a California district from its location, income, population and housing.

Linear regression explains **65%** of the variation in prices on validation data, with a typical error (RMSE) of about **$68,000**.

![Map of California districts coloured by house value](images/price_map.png)

## What the data shows

- Income is the strongest signal: its correlation with house value is 0.69.
- Districts near the ocean cost more, and inland districts cost less.
- House values are cut off at $500,000, which shows up as a flat line at the top of the income chart.

![Median income against median house value](images/income_vs_price.png)

## Results

| Model | RMSE, training | RMSE, validation | R², validation |
| --- | --- | --- | --- |
| Linear regression | $67,603 | **$68,286** | **0.650** |
| SGD regression | $67,944 | $68,327 | 0.650 |

Training and validation errors are almost equal, so the models are not overfitting. They are too simple for the pattern in the data.

## How it works

1. **Data:** `housing.csv`, 20,640 districts. Only `total_bedrooms` has missing values (207).
2. **New features:** rooms per household, bedrooms per room, people per household.
3. **Split:** 14,035 districts for training, 3,509 for validation, 3,096 for testing.
4. **Preparation:** a scikit-learn pipeline fills gaps with the median, scales the numbers and encodes the distance to the ocean. It learns from the training data only.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook california-house-price-prediction.ipynb
```

## Known limitations

- Only linear models were trained. Tree-based models are the next step.
- The test split has not been scored yet.
- Because values stop at $500,000, the model cannot learn the real price of the most expensive districts.

This was an assignment for the Machine Learning Track at Genius Technology Center, September 2025.

## Author

Tarek Magdy, Computer Science student at El Shorouk Academy, Cairo

[Portfolio](https://tarek-magdy.vercel.app) | [LinkedIn](https://www.linkedin.com/in/tarekk05) | [Email](mailto:tarikkmagdy@gmail.com)
