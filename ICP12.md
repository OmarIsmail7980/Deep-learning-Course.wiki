In this ICP we are implementing RNN using LSTM to git rid of any overfitting. 

for the first problem we needed to predict a text using the saved model. At first, we need to encode the text so the model can understand and make prediction since the model can't understand text.

The code I used for text encoding is this and the output of the prediciton: 

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP12/screenshot/1code.jpg)


After that, we performed hyperparameter tuning using Grid Search CV. the parameters I'm optimizing were the batch size and number of epochs. it took long time to execute this step. I reused this code for the spam detection dataset too. I can't get an output form grid search cv, the code was running for more than 2 hours without an output even though I was using Google's GPU and TPU.

The code I used is below:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP12/screenshot/gridcv.jpg)

Output:



After that we performed all the step using Spam detection dataset

code and output:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP12/screenshot/3code.jpg)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP12/screenshot/3.5code.jpg)


YouTube link: https://youtu.be/YnnRCxMqkeo
