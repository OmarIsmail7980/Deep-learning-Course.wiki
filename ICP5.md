# In this ICP we will implement Linear regression and find outliers

First, we will find outliers of the Garage Area in the House Price dataset link: https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/source/data.csv. I used 2 methods, the first is the z score. Any data point outside of 3 standard deviation of the mean will be considered an outlier, since about 99% of the data points are within 3 standard deviation of the mean. After that, I created a new data frame which only counts for data points inside of the 3 standard deviations. The second method is the interquartile Range which considers anything outside of 75th and 25th percentile as an outlier. The new data frame will only consider the data points inside quantiles. The z score only found 7 outliers while the second method found 21 outliers. 

outliers:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/outliers.png)

Results

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/1result.png)

The scatter plots bellow highlights the data points it selected as outliers using their method

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/1.7result.png)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/1.5result.png)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/1code.png)

Next, We will look in the restaurant Revenue dataset link: https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/source/ResturantRev.csv . We will try to predict the revenue using multiple linear regression model. First I dropped the ID column since it will not contribute anything to the model. Then we will encode the categorical features. After the model train with the data we see that the model does poorly, to fix that the model will be trained again only using the highly correlated features. Those features are City Group, P2, P6, P28, P29, revenue. The accuracy didn't get better at all, a reason for that is those features have small correlation with the dependent variable so it doesn't really matter what features will are used the accuracy will not be good.
first result:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/3result.png) 

second result:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/2result.png)

Correlation of the features against Revenue

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/corr1.png)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/corr2.png)

The code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP5/Screenshots/2%263code.png)

Video link: https://youtu.be/r4slSf61-KI