# This ICP is about Clustering

We will try to cluster the CC dataset, this dataset have usage behavior of 9000 active users during the last six months. Some of the features in the dataset are Purchases, Balance, Purchase Frequency. The first we will be doing will be to check for null values inside the dataset. After running the code the Minimum Payments feature was the only with null values. I used the fillna() function to fill the null values with the mean of the feature. 

code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP6/screenshots/1CODE.png)

Before an after The null values were replaced:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP6/screenshots/1RESULT.png)


To get the best number of clusters I used the elbow method using WCSS which shows that 2 and 3 clusters will be the best option. But since 2 had sharper decline than 3 I chose 2.

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP6/screenshots/1.2RESULT.png)

After figuring out the number of clusters I fitted the model Calculate the silhouette score which was 0.511 which is not that bad. How about we fit the model using standardized features it might give us a better result since the numbers will be in the same range. After standardization the silhouette score came down to 0.298, which is a big drop then where we were. We will try to fit model using PCA which brought the silhouette score to 0.3267.  

Code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP6/screenshots/2CODE.png)


silhouette score for all three models:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP6/screenshots/RESULT.png)

link for the video: https://youtu.be/qCim8Z2DJ2k
 

