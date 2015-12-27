1. Preprocess:
   Divided original training data into internal training and validation data. 

a. Most attributes kept their distribution shape into the internal validation data, but the humidity is in a different distribution now. 
b. Some attributes are not in a Gaussian distribution, in data preparation step, consider transforming those variables.

2. Data transformation and feature engineering

a. in R we already already constructed new features, wday, mday, month, year, hour. 
b. normalize numerical data, factorize categorical data #test performance of data in later stage without those transform#
c. transform features to make their distribution gaussian #didn't work out#

3. Select features--with combination of model selection

   Set benchmark: use the mean count of internal training set as prediction value, compute benchmark MSE in internal validation set----32700
   our model list----linear regression, k-nearest, lasso, ridge, PCR, PLS, Polynomial regression(after we plot simple regression), regression splines, smoothing splines, GAM, tree methods(bagging, boosting)

   Linear regression----after some subset method (best subset, step-wise), chose variables and fitted in internal.training, tested in internal.validation, MSE--20064.76--improvement, but not significant----plot this function, doesn't meet assumptions of linear regression model.
   K-nearest


   
