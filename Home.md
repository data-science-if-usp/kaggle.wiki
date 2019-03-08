# Report

## Predict Future Sales

In [this web](https://www.kaggle.com/c/competitive-data-science-predict-future-sales) site you can find the competition statement.

### Discussions on 2019-03-07

1. Observations

- Complex data set:

  * Items $ are not constant with time.

  * Item $ also changes by shop.

  * There are items in the test data that do not appears in the training data.

2. Possible approaches:

 - Take the shops that are both in the test and the train and predict their sales.

   **Extended Train**

   | (shop_id, item_id) | N/month | price | prediction |
   | --- | --- | --- | --- |
   | known | known | known | known  |
   | - | - | - | - |   
   | - | - | - | - 

 - With this information we can build (compute): 

   * F(shop_id,Iten_id, or other more meaningful features) = #_sales

   * to make predictions for the items that only appear in the test.

3. Closing:

 - As an initial step we can consider the train/test known pairs.

  * Prediction: from the 34 months, use the first 33 months to predict the 34th month. 

  * Evaluate a rms with these predictions and observations
