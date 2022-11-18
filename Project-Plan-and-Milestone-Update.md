Project Milestone


Project Goal

The goal of the project is to predict the time consumption of each orders received by Amazon. The original data is from more than 40 Indian order sites .

<>< …
Timeline

Plan

<>< …
Task 1: Business and Data Understanding.

-Within the first week, our mission is to understand the given data and do Exploratory Data Analysis in order to gain more actionable insight into phase 2. After conducting statistical tests and drawing conclusion based on multiple graphs we found:

Univariate, Bivariate analysis

How data within each columns distributed, basic stats description like min, max, meadian, quantile table, etc... ---> Finding out outliers, NaN, Empty data, and decoding decoded column.

How each column related to targeted predicting variable ---> Recognizing patterns in order to manipulate algorithm parameter later in modelling phase_ Uni
As we can see: Age, Vehicle conditions, Weather, Order type, and Distance are quite equally distribute. While ratings, vehicles type, time taken, Road traffic is quite skewed. We should pay particular attention to the skewed features. It may profoundly affect the model result later.

2 .Fit Distribution on Targeted Predicting variable( Time taken )

What kind of distribution data column Time taken belongs to, in this case Weibull and Lognormal Distribution are better fit than the normal distribution. ---> which mean data prediction will have a higher probability to be skewed to the left.
Fit

3 .Pearson Correlation Matrix

How strong each collumns in the dataset correlate with each others. ---> Which features have a stronger correlation to the target variable
Pearson Cormax
As we see, each features have a low correlation with each others which is good because that prove these features are useful in their own way. On the other hand, they all have a weak correlation with the targeted variables.

Visualization between 3 and more features.
-Visualization show that there are some weird distribution in the distance variable. They should be continuous but when visualized they looked like that of categorical.

-On a different note, Feature like Festival, Multiple Delivery, Ratings, and Age have distinct characteristics that can be important in the next phase. For example, If Example is YES then time taken gonna be likely higher than 40, if multiple delivery is 3 then time taken is highly gonna be around 50. Rating over 4.5 performed much better when the lower rating perform quite similarly. The higher the age the longer time it take to complete an order, however with only a small margin.

-One suprise is that Traffic Density seems to have less affect that we anticipated. They are quite similarly distributed with the only exception of when traffic equals HIGH.

Visual