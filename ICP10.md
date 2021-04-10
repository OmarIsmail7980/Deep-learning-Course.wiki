On the first problem we needed to find an error inside the code. The error I found was there was no input_dim specified in the input layer. I used .shape function which allowed to use the number of predictors to determine the number of features or the input dimension. after I did that the code ran fine. The final validation accuracy I achieved was 50%


code output:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP10/Screenshots/1result.jpg)

Next I tried to place embedding layer and see if that will improve the accuracy. after I placed the embedding layer and flattened it I recieved a validation accuracy of 50%. which was the something, the embedding layer didn't improve the deep learning model that much.



code output:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP10/Screenshots/2%20result.jpg)

Code for the questions above:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP10/Screenshots/1code.jpg)


Next I performed the same steps using 20 news groups dataset. first I had to load the data, then I assigned the a variable the feature inside laoded 20 new group which is called Data. and target as the y variable. for the vocab_size I made it 1000 and I implemented it using a embedding layer. The validation accuracy I received was 81% which is pretty good.

code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP10/Screenshots/2code.jpg)


output:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP10/Screenshots/3%20result.jpg)


Video link: https://youtu.be/F-TT4kAaP7o




