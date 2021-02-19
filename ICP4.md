# Hello to ICP4
## This ICP was about Machine learning, train test split and correlation of features against the Target

First, I conducted an analysis on the titanic data set(a very popular dataset on Kaggle)link:https://www.kaggle.com/c/titanic.
I looked on to whether the sex of an individual made difference in whether that individual or not. To check that I made a plot which counts the sex of survivors. the plot showed that way many females survived than males.
![survivors sex on the titanic ](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/1result2.png)
the next step I did is to check the correlation coefficient. The correlation coefficient was around 0.54, which shows that there is a correlation between the features. From this I concluded that Sex feature shouldn't be dropped from the dataset since the sex of an individual have an impact on the chances of survival
![correlation between sex and survivor](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/1result.png)

The code I used to accomplish the task:
![code](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/1code.png)

The next problem is to use Naive Bayes and Linear SVM Methods to predict the type of glass using glass dataset link:https://www.kaggle.com/uciml/glass
First, I checked if there is any null values in the dataset. Then I ran a for loop which printed out the correlation coefficient of the feature and target feature.
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/2%263step.png)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/correlation.png)

This will show us which feature will have a good impact on our model. After splitting data to train and test, I trained my model using GaussianNB. The test result was bad across the board, the model didn't perform that well. So I proceeded to only train the model on the features with the highest correlation coefficient. For NB model the accuracy jumped from 18%-23% which isn't that exciting. However, for the Linear SVM model the Accuracy went from 25%-55% which was a lot better.

NB results:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/2result.png)

Linear SVM results:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/3result.png)

Code for NB and linear SVM:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/2code.png)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP4/Screenshots/3code.png)


Link to video: https://youtu.be/-gz2B4JfuYQ
