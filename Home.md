Welcome to the Math289_BNP wiki!

**Manipulate and combine data**  
Combine test data and training data(minus response variable) to look at 228714 total data points with 132 columns (predictors). Out of these 131 are actual predictors since one of the variables “ID” is not a feature but an identifier of the data point.

**Handle Missing Values**  
( either pick important predictors and then fill missing values OR fill missing values and then pick important predictors )
Look at the distribution of missing variables in these 131 predictor variables and find a way to fill in missing values.

**Predictor/ Feature Selection**  
Look at variables with strong correlation to remove them as they won’t add extra information to model. The methods for this include- chaining, correlation coefficient tests, 
Using decision trees (random forests)
Principal component analysis

**Divide Training dataset into model train and model test**  
Divide given training dataset into 2 parts (model train and model test), these are to be used for cross-validation of the model we build, before making a submission to the contest. Various subsets need to be created and the results iterated over these.

**Train model using model train dataset**   
With the selected predictors use the model training dataset and their response values to train a specific kind of models i.e. get the parameter values that best fit the data ( e.g. for logistic regression using v1-v50, we’ll get coefficients corresponding to 50 variables + intercept)

Kinds of models to try:
Logistic regression (predicts probabilities directly)

**Cross validate model using model test dataset**  
Once the model has been generated, use the model test data and predict the target values using the model. Compare the predicted values to the actual values of the model test data and see how good is the model that we have used. If it is good enough, then proceed.

**Compute values for actual test dataset and make submission file**  
After the model has been generated and validated, use test data and predict the target values using the model. If probabilities are generated directly by model then good else find a way to convert response output into probability (number between 0 and 1). This output is to be submitted to the contest.
